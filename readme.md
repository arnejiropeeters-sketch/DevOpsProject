# DevOps Stack & Homelab (`example.com`)

> [!NOTE]
> Centraal overzicht en setup-handleiding voor alle zelf-gehoste diensten, Docker-netwerkisolatie, **Authentik** Single Sign-On met **Traefik ForwardAuth**, volume-mounts en de volledige deploymentprocedure voor `${DOMAIN}` (in voorbeelden weergegeven als `example.com`).

---

## Inhoudsopgave

- [Snelkoppelingen](#snelkoppelingen)
- [Architectuur & Netwerkstructuur](#architectuur--netwerkstructuur)
  - [Verkeersstroom, Authenticatie & Netwerksegmentatie](#verkeersstroom-authenticatie--netwerksegmentatie)
  - [Media-automatisering (Service 1)](#media-automatisering-service-1)
  - [Overzicht van Docker-netwerken](#overzicht-van-docker-netwerken)
- [ForwardAuth, Volumes & Opslag](#forwardauth-volumes--opslag)
  - [Hoe ForwardAuth werkt](#hoe-forwardauth-werkt)
  - [Authentik-volumes & Blueprints](#authentik-volumes--blueprints)
  - [Read-only (`:ro`) mounts & Backup-volumes](#read-only-ro-mounts--backup-volumes)
- [Diensten](#diensten)
- [Deployment & Stap-voor-Stap Setup](#deployment--stap-voor-stap-setup)
- [Troubleshooting & Handige Commando's](#troubleshooting--handige-commandos)

---

## Snelkoppelingen

Alle onderstaande services lopen via HTTPS achter **Traefik** op `example.com` (`${DOMAIN}`) en zijn beveiligd via **Authentik**:

| Dienst | Categorie | URL |
| :--- | :--- | :--- |
| **Authentik** | Identity & SSO | https://auth.example.com |
| **Miniaturen Database** | Service 2 • Webapp | https://miniapp.example.com |
| **Jellyfin** | Service 1 • Media | https://jellyfin.example.com |
| **Seerr** | Service 1 • Aanvragen | https://seerr.example.com |
| **Nextcloud** | Service 3 • Cloud | https://nextcloud.example.com |
| **Vaultwarden** | Service 4 • Password Manager | https://vault.example.com |

---

## Architectuur & Netwerkstructuur

### Verkeersstroom, Authenticatie & Netwerksegmentatie

Alle externe en interne HTTPS-aanvragen komen binnen op **Traefik**. Voor beveiligde subdomeinen controleert Traefik eerst via `authentik-auth@docker` (**ForwardAuth**) of een gebruiker is ingelogd en gemachtigd in **Authentik**. Databases draaien in gescheiden `internal: true` Docker-netwerken zodat ze niet rechtstreeks vanaf buitenaf benaderbaar zijn.

```text
Client / Browser (Cloudflare Tunnel / LAN)
       │
       ▼  HTTPS :443 (*.example.com)
┌───────────────────────────────────────────────────────────┐
│                   Traefik Reverse Proxy                   │
│             traefik_proxy (TLS + Router Rules)            │
│               Middleware: authentik-auth@docker           │
└───────┬──────────────────┬──────────────────┬─────────────┘
        │                  │                  │
        ▼ (ForwardAuth)    │                  │
┌───────────────────┐      │                  │
│   Authentik SSO   │      │                  │
│    (proxy-net)    │      │                  │
│ server:9000 + wkr │      │                  │
└─────────┬─────────┘      │                  │
          ▼                │                  │
   [auth_postgres]         │                  │
  auth-db-net (intern)     │                  │
                           │                  │
       ┌───────────────────┴───────┬──────────┴──────────┐
       ▼                           ▼                     ▼
┌─────────────────────────┐ ┌──────────────────┐ ┌─────────────────────────┐
│ Service 1 — Mediaspeler │ │ Service 2 — App  │ │ Service 3 — Nextcloud   │
│       (media-net)       │ │  (miniweb-net)   │ │       (cloud-net)       │
│ • Jellyfin (:8096)      │ │ service2_        │ │ service3_nextcloud (:80)│
│ • Seerr (:5055)         │ │ databasewebsite  │ └────────────┬────────────┘
│ • Sonarr (:8989)        │ │ (:3000)          │              ▼
│ • Radarr (:7878)        │ └────────┬─────────┘      [service3_postgres]
│ • Prowlarr (:9696)      │          ▼               cloud-db-net (internal)
│ • qBittorrent (:8081)   │ [service2_postgres]
│   (gedeeld /media)      │ database-net (int.)
└─────────────────────────┘

       ┌───────────────────┴───────────────────┐
       ▼                                       ▼
┌─────────────────────────────┐ ┌─────────────────────────────┐
│ Service 4 — Vaultwarden     │ │ Dashboard & Backup          │
│         (vault-net)         │ │         (dash-net)          │
│ service4_vaultwarden (:80)  │ │ devops_dashboard (:80)      │
│                             │ │ + backup service            │
└─────────────────────────────┘ └─────────────────────────────┘
```

### Media-automatisering (Service 1)

Binnen `stacks/mediaspeler.yml` praten de containers rechtstreeks met elkaar via hun interne hostnamen (`service1_jellyfin`, `service1_sonarr`, `service1_radarr`, `service1_prowlarr`, `service1_qbittorrent`) en delen ze hetzelfde `/media`-padschema.

```text
┌───────────────────┐      ┌────────────────────────┐      ┌───────────────────┐
│       Seerr       │─────▶│    Sonarr & Radarr     │─────▶│     Prowlarr      │
│ service1_seerr    │      │ service1_sonarr:8989   │      │ service1_prowlarr │
│      (:5055)      │      │ service1_radarr:7878   │      │      (:9696)      │
└───────────────────┘      └───────────┬────────────┘      └───────────────────┘
                                       │
                                       ▼
                           ┌────────────────────────┐      ┌───────────────────┐
                           │      qBittorrent       │─────▶│     Jellyfin      │
                           │ service1_qbittorrent   │      │ service1_jellyfin │
                           │        (:8081)         │      │      (:8096)      │
                           └────────────────────────┘      └───────────────────┘

Gedeelde opslag (/media):
├── media/downloads                -> Actieve & voltooide downloads (qBittorrent)
├── media/movies (of media/films)  -> Geïmporteerde films (Radarr -> Jellyfin)
└── media/TV                       -> Geïmporteerde series (Sonarr -> Jellyfin)
```

> [!TIP]
> Door alle `*arr`-containers en qBittorrent hetzelfde `/media`-padschema te geven, kan Docker bestanden direct verplaatsen zonder ze eerst te kopiëren.

### Overzicht van Docker-netwerken

| Netwerk | Rol | Aangesloten onderdelen |
| :--- | :--- | :--- |
| `proxy-net` | Reverse proxy & auth-verkeer | Traefik, Authentik |
| `auth-db-net` | Geïsoleerde database voor Authentik | `authentik_server`, `authentik_worker`, `auth_postgres` |
| `media-net` | Mediaspeler- en downloadstack | Traefik, Jellyfin, Seerr, Sonarr, Radarr, Prowlarr, qBittorrent |
| `miniweb-net` | Frontend voor de miniaturen-app | Traefik, `service2_databasewebsite` |
| `database-net` | Intern databasenetwerk (`internal: true`) | `service2_databasewebsite`, `service2_postgres` |
| `cloud-net` | Frontend voor Nextcloud | Traefik, `service3_nextcloud` |
| `cloud-db-net` | Intern databasenetwerk (`internal: true`) | `service3_nextcloud`, `service3_postgres` |
| `vault-net` | Frontend voor Vaultwarden | Traefik, `service4_vaultwarden` |
| `dash-net` | Frontend voor dashboard & backups | Traefik, `devops_dashboard`, backup-service |

---

## ForwardAuth, Volumes & Opslag

### Hoe ForwardAuth werkt

Met **ForwardAuth** laat **Traefik** een inkomend verzoek eerst valideren bij **Authentik** voordat het wordt doorgestuurd naar de achterliggende applicatie:

1. Een client opent een beveiligd subdomein achter Traefik (bijv. `nextcloud.example.com` of `vault.example.com`).
2. Traefik stuurt eerst een auth-check naar de **Authentik Proxy Outpost** (`authentik-auth@docker`, bijv. `mode: forward_single`).
3. Bij een niet-ingelogde of niet-geautoriseerde sessie volgt een `302`-redirect naar Authentik (`auth.example.com`).
4. Na succesvolle login wordt het verzoek doorgelaten naar de doelcontainer, eventueel aangevuld met identity-headers.

* **Webinterfaces vs. clients:** ForwardAuth past het best op browser-webinterfaces; native clients, API-verzoeken of mediastrams (zoals Jellyfin-clients) kunnen een eigen loginflow of uitzondering vragen.
* **Outpost-koppeling:** Een `ProxyProvider` werkt pas zodra hij aan een outpost is gekoppeld en de Traefik-middleware actief is.
* **Configuratie via omgevingsvariabelen vs. blueprints:** `AUTHENTIK_...`-variabelen zijn bedoeld voor basis- en bootstrap-instellingen; objecten zoals `ProxyProvider`, `Application` en outpost-koppelingen leg je declaratief vast in een blueprint (zoals `./auth/blueprints/authenticatie.yml`) of maak je aan via de UI/API.

### Authentik-volumes & Blueprints

```yaml
volumes:
  - ./auth/media:/media
  - ./auth/custom-templates:/templates
  - ./auth/blueprints:/blueprints/custom
```

* **`./auth/media:/media`**: bewaart geüploade logo's, applicatie-icoontjes en achtergrondafbeeldingen van **Authentik zelf** (staat los van je Jellyfin-/Seerr-mediabibliotheek).
* **`./auth/custom-templates:/templates`**: bewaart eigen e-mail- of HTML-templates voor Authentik.
* **`./auth/blueprints:/blueprints/custom`**: koppelt de lokale blueprintmap (met `authenticatie.yml`) aan de server en worker zodat blueprints ontdekt en toegepast kunnen worden.

### Read-only (`:ro`) mounts & Backup-volumes

```yaml
volumes:
  - ../backups:/backups
  - ../.env:/source/.env:ro
  - ../certs:/source/certs:ro
  - ../auth/:/source/auth:ro
  - ./service1:/source/service1:ro
  - ./service2:/source/service2:ro
  - ./service3:/source/service3:ro
  - ./service4:/source/service4:ro
```

* **`:ro` (read-only / alleen-lezen):** De container mag de bronmappen en -bestanden wel **lezen**, maar **niet wijzigen of verwijderen**. Dit voorkomt per ongeluk overschrijven van `.env`, certificaten of configuratie en beperkt schade bij een gecompromitteerd containerproces.
* **Zonder `:ro` (`../backups:/backups`):** Hier mag de container wél nieuwe backup-bestanden wegschrijven.

---

## Diensten

<details>
<summary><strong>Traefik (<code>traefik_proxy</code>)</strong> — Reverse proxy, TLS &amp; routing</summary>

* **Algemeen doel:** Moderne reverse proxy en load balancer die op basis van Docker-labels en dynamic-configbestanden HTTP/HTTPS-verkeer naar de juiste container stuurt.
* **Motivatie:** Maakt het mogelijk om diensten over meerdere Compose-stacks en subdomeinen op poort `443` te ontsluiten met TLS en centrale authenticatie zonder handmatige proxy-herstarts.
* **Technische opmerkingen:** Verbonden met `proxy-net`, `dash-net`, `media-net`, `vault-net`, `miniweb-net` en `cloud-net`. Leid poort `80` om naar `websecure` (`:443`) en laadt `./certs:/etc/traefik/certs:ro` via `--providers.file.filename=/etc/traefik/certs/dynamic.yml`.

</details>

<details>
<summary><strong>Authentik (<code>authentik_server</code> &amp; <code>authentik_worker</code>)</strong> — Identity Provider &amp; SSO</summary>

* **Algemeen doel:** Open-source Identity Provider en SSO-platform voor gebruikersbeheer, loginflows en autorisatie.
* **Motivatie:** Centraliseert authenticatie via Traefik ForwardAuth (`authentik-auth@docker`) en maakt gecontroleerde toegang mogelijk (bijv. via een groep zoals `homelab-users`).
* **Technische opmerkingen:** Draait met `authentik_server` (`:9000`), `authentik_worker` en `auth_postgres` op `auth-db-net`, met `./auth/blueprints` gemount op `/blueprints/custom`.

</details>

<details>
<summary><strong>Dashboard (<code>devops_dashboard</code>)</strong> — Startpagina &amp; documentatie</summary>

* **Algemeen doel:** Centrale startpagina en technische documentatie met links naar alle subdomeinen.
* **Motivatie:** Bundelt URL's, netwerkopzet en setupstappen op één plek.
* **Technische opmerkingen:** Draait als `nginx:alpine`-container op `dash-net` achter Traefik (`websecure`, TLS).

</details>

<details>
<summary><strong>Miniaturen Database Applicatie (<code>service2_databasewebsite</code>)</strong> — Custom Node.js + PostgreSQL app</summary>

* **Algemeen doel:** Node.js-webapplicatie voor het beheren en raadplegen van een miniaturencollectie in PostgreSQL.
* **Motivatie:** Voorbeeld van een eigen full-stack applicatie met gescheiden front- en backendnetwerken en database-healthchecks.
* **Technische opmerkingen:** Luistert op poort `3000` op `miniweb-net` (`https://miniapp.example.com` met `authentik-auth@docker`) en communiceert via `database-net` (`internal: true`) met `service2_postgres` (`postgres:16-alpine`).

</details>

<details>
<summary><strong>Jellyfin (<code>service1_jellyfin</code>)</strong> — Mediaserver</summary>

* **Algemeen doel:** Open-source mediaserver voor het indexeren en streamen van films en series.
* **Motivatie:** Volledig eigen beheer over de mediabibliotheek zonder externe cloud-accounts.
* **Technische opmerkingen:** Bereikbaar via `https://jellyfin.example.com` op poort `8096` met BaseUrl `/service1/jellyfin` en hostnaam `service1_jellyfin`.

</details>

<details>
<summary><strong>Seerr (<code>service1_seerr</code>)</strong> — Media-aanvragen &amp; discovery</summary>

* **Algemeen doel:** Interface waarmee gebruikers films en series kunnen zoeken en aanvragen.
* **Motivatie:** Sluit aan op Jellyfin, Sonarr en Radarr om aanvragen automatisch in de juiste download- en kwaliteitsflow te zetten.
* **Technische opmerkingen:** Draait op `https://seerr.example.com` (intern poort `5055`) en koppelt intern met `service1_jellyfin`, `service1_sonarr` en `service1_radarr`.

</details>

<details>
<summary><strong>Nextcloud (<code>service3_nextcloud</code>)</strong> — Cloudopslag &amp; samenwerking</summary>

* **Algemeen doel:** Zelf-gehost platform voor bestanden, synchronisatie, agenda's en documenten.
* **Motivatie:** Eigen eigendom over persoonlijke en projectbestanden.
* **Technische opmerkingen:** Draait op `https://nextcloud.example.com` op `cloud-net` met `service3_postgres` op het geïsoleerde netwerk `cloud-db-net`.

</details>

<details>
<summary><strong>Vaultwarden (<code>service4_vaultwarden</code>)</strong> — Wachtwoordkluis</summary>

* **Algemeen doel:** Bitwarden-compatibele wachtwoordkluis voor wachtwoorden, API-sleutels en 2FA-geheimen.
* **Motivatie:** Veilige opslag onder eigen beheer over HTTPS.
* **Technische opmerkingen:** Bereikbaar via `https://vault.example.com` op `vault-net` met persistente data op `../service4/vaultwarden/data:/data`.

</details>

---

## Deployment & Stap-voor-Stap Setup

De infrastructuur wordt aangestuurd vanuit de hoofd-`docker-compose.yml` die via `include:` de deelstacks in `stacks/*.yml` samenbrengt. Doorloop onderstaande fases bij een nieuwe uitrol in deze volgorde.

### Fase 1: Omgevingsvariabelen, Domein in `authenticatie.yml`, Certificaten, Rechten & Containers Starten

1. **`.env` aanmaken en invullen:** hernoem `.env.example` naar `.env` in de hoofdmap en vul alle benodigde variabelen in (`DOMAIN=example.com`, database-gebruikers en -wachtwoorden, `AUTHENTIK_SECRET_KEY` en API-keys/inloggegevens voor de media-apps):
   ```bash
   mv .env.example .env
   nano .env
   ```
2. **Domein aanpassen in `authenticatie.yml` (en blueprint):** Controleer `stacks/authenticatie.yml` en het blueprint-bestand in `./auth/blueprints/` (bijv. `authenticatie.yml`) en vervang `example.com` door je eigen domeinnaam (of `${DOMAIN}`), zodat routers, `AUTHENTIK_HOST` en de outpost kloppen.
3. **TLS-sleutels en certificaten plaatsen:** Zet je sleutels, certificaten en `dynamic.yml` in `./certs/` zodat Traefik op poort `443` geldig TLS kan aanbieden.
#### TLS-certificaten aanmaken voor `./certs/` en Traefik

Traefik laadt TLS-certificaten en `dynamic.yml` uit `./certs/` (gemount op `/etc/traefik/certs:ro`). Kies één van onderstaande methodes om certificaten voor `*.arne-peeters.be` (of jouw `${DOMAIN}`) aan te maken:

##### Optie A: Lokaal vertrouwd certificaat met `mkcert` (aanbevolen voor lokaal testen)
1. Installeer `mkcert` op je host en installeer de lokale Root CA:
   ```bash
   mkcert -install
   ```
2. Genereer een wildcard- en hoofddomeincertificaat in `./certs/`:
   ```bash
   mkdir -p ./certs
   mkcert -cert-file ./certs/cert.pem -key-file ./certs/key.pem "domein"
   ```
3. Controleer dat `./certs/cert.pem`, `./certs/key.pem` en `./certs/dynamic.yml` aanwezig zijn en leesbaar voor Traefik (`chmod 644 ./certs/*.pem`).

##### Optie B: Self-signed certificaat met `openssl`
Als `mkcert` niet beschikbaar is, kun je een self-signed certificaat aanmaken met Subject Alternative Names (SAN):
```bash
mkdir -p ./certs
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout ./certs/key.pem \
  -out ./certs/cert.pem \
  -subj "/CN=arne-peeters.be" \
  -addext "subjectAltName=DNS:domein,DNS:*.domein"
chmod 644 ./certs/*.pem
```

##### Koppelen in `./certs/dynamic.yml` en Traefik herladen
Zorg dat `./certs/dynamic.yml` verwijst naar `/etc/traefik/certs/cert.pem` en `/etc/traefik/certs/key.pem` onder `tls.certificates`, en herstart daarna Traefik:
```bash
docker compose up -d --force-recreate traefik
docker logs traefik --tail 40
```
* **Verificatie:** Open `https://auth.domein` (of een ander subdomein) in de browser en controleer het slotje/certificaatdetails; bij `mkcert -install` op je werkstation wordt het certificaat vertrouwd zonder browserwaarschuwing, terwijl `docker logs traefik` geen TLS-laadfouten toont.
4. **Bestandsrechten voor Jellyfin-configuratie instellen:** Maak de lokale configuratiemap voor Jellyfin aan (pas het pad aan als jouw `/config`-volume in `stacks/mediaspeler.yml` anders heet) en geef deze de juiste eigenaar en schrijfrechten (`1000:1000`), zodat Jellyfin zonder *Permission denied*-fouten configuratiebestanden kan aanmaken en bijwerken:
   ```bash
   mkdir -p ./service1/jellyfin/config
   sudo chown -R 1000:1000 ./service1/jellyfin/config
   chmod -R 755 ./service1/jellyfin/config
   ```
5. **Compose-configuratie valideren en stack starten:**
   ```bash
   docker compose config --quiet
   docker compose up -d
   ```

### Fase 2: Authentik Initialiseren & Blueprint Importeren

1. **Admin-account aanmaken:** Open `https://auth.<jouw-domein>` (in de voorbeelden: `https://auth.example.com`) en stel je beheerdersaccount in.
2. **Blueprint importeren/activeren:** Vul eerst je domeinen juist in in authenticatie.yml. Ga dan in de Authentik Admin Interface naar **Customize → Blueprints** (of **Blauwdrukken**) en importeer/activeer je blueprint uit `./auth/blueprints` (`authenticatie.yml`).
3. **Werking controleren:** Controleer dat de providers, applicaties en de ForwardAuth-outpost actief zijn en dat de beveiligde subdomeinen doorsturen naar Authentik.

#### Eigen `logo.png` en achtergrondafbeelding via `./auth/media` instellen in Authentik

Omdat `./auth/media` in de Authentik-stack gemount is op `/media`, kun je je eigen bestanden rechtstreeks op de host in de map `media` plaatsen en ze daarna in **Edit Brand** koppelen:

1. **Bestanden in `./auth/media` plaatsen:** Zet je `logo.png` en achtergrondafbeelding (bijv. `background.jpg` of `background.png`) in `./auth/media/public/` op de host (maak de map aan als die nog niet bestaat) en controleer dat de bestanden leesbaar zijn voor de container
2. **Bestanden koppelen in brands** ga in het authentik dashboard naar brands en klik op aanpassen en vul bij het logo of afbeelding die je wilt aanpassen het pad zoals het in het yml file staat.
3. **Tekst op inlogpagina aanpassen** ga naar flows in het authentik dashboard en kies edit en vul de tekst die je wil aanpasen in.

### Fase 3: Jellyfin Bibliotheken & Admin-account

1. **Startwizard en admin-account:** Open `https://jellyfin.<jouw-domein>` (`https://jellyfin.example.com`) en maak je beheerdersaccount aan.
   > [!WARNING]
   > Krijg je fouten bij het wegschrijven van de configuratie of `Permission denied`? Herstel dan de rechten op `./service1/jellyfin/config` (`sudo chown -R 1000:1000 ./service1/jellyfin/config`) en herstart de Jellyfin-container.
2. **Filmbibliotheek toevoegen:** Voeg een bibliotheek toe met type **Films (Movies)** en koppel `media/films` (of `media/movies`).
3. **Seriebibliotheek toevoegen:** Voeg een bibliotheek toe met type **Series (Shows)** en koppel `media/TV`.
4. **Wizard afronden:** Stel metadata-opties naar wens in, rond de wizard af en log in.

### Fase 4: Radarr & Sonarr Basisconfiguratie

1. **Eerste login aanmaken:** Open Radarr en Sonarr via hun interne adres en maak het verplichte login-account aan.
2. **Root folders toevoegen:** Ga in beide apps naar **Settings → Media Management → Add Root Folder**:
   * **Radarr:** voeg `media/movies` én `media/downloads` toe.
   * **Sonarr:** voeg `media/TV` én `media/downloads` toe.

### Fase 5: Seerr Koppelen aan Jellyfin, Radarr & Sonarr

1. **Jellyfin koppelen:** Open `https://seerr.<jouw-domein>` (`https://seerr.example.com`) en vul bij de **Jellyfin**-server in:

   | Veld in Seerr | Waarde |
   | :--- | :--- |
   | **URL** | `service1_jellyfin` |
   | **Base URL** | `/service1/jellyfin` |
   | **Accountgegevens** | E-mailadres, gebruikersnaam en wachtwoord van Jellyfin |

2. **Radarr en Sonarr koppelen:**
   * Vink **Default Server** aan en geef een herkenbare **Server Name**.
   * Gebruik als URL `service1_radarr` (voor Radarr) en `service1_sonarr` (voor Sonarr).
   * Vul de bijbehorende **API Key** uit `.env` in, klik op **Test**, kies de gewenste kwaliteit en klik op **Save**.

### Fase 6: Prowlarr Indexers & Applicaties Koppelen

1. **Account aanmaken:** Open Prowlarr via het interne adres en maak een login-account aan.
2. **Radarr en Sonarr toevoegen onder Applications:** Ga naar **Apps → +** en stel in:

   | Applicatie | Prowlarr Server | Doelserver | Authenticatie |
   | :--- | :--- | :--- | :--- |
   | **Sonarr** | `http://service1_prowlarr:9696` | `http://service1_sonarr:8989` | API Key uit `.env` |
   | **Radarr** | `http://service1_prowlarr:9696` | `http://service1_radarr:7878` | API Key uit `.env` |

3. **Indexers instellen:** Ga naar **Indexers** en voeg de gewenste indexers toe.

### Fase 7: qBittorrent Downloadclient Koppelen

1. **Downloadclient toevoegen in Sonarr en Radarr:** Ga naar **Download Client → + → qBittorrent**:
   * **Naam:** vrije keuze
   * **Host:** `service1_qbittorrent`
   * **Port:** `8081`
   * **Inloggegevens:** gebruikersnaam en wachtwoord uit `.env`
2. **Downloadpad instellen in qBittorrent:** Stel in qBittorrent de downloadmap in op `media/downloads` zodat Radarr en Sonarr voltooide downloads kunnen verwerken.

### Fase 8: Nextcloud Initialiseren (Service 3)

1. **Beheerdersaccount aanmaken:** Open `https://nextcloud.<jouw-domein>` (`https://nextcloud.example.com`) en maak een beheerdersgebruiker met sterk wachtwoord aan.
2. **Databasekoppeling controleren:** Met `POSTGRES_HOST=nextcloud-db`, `POSTGRES_DB`, `POSTGRES_USER` en `POSTGRES_PASSWORD` uit `stacks/nextcloud.yml` verbindt Nextcloud met `service3_postgres` zonder SQLite te gebruiken.
3. **Wizard afronden & proxyheaders checken:** Installeer de basisapps en controleer onder **Beheerinstellingen → Overzicht** of reverse-proxyheaders (`OVERWRITEPROTOCOL=https`) zonder waarschuwingen staan.

### Fase 9: Vaultwarden Account Aanmaken & Registraties Vergrendelen (Service 4)

1. **Hoofdaccount registreren:** Open `https://vault.<jouw-domein>` (`https://vault.example.com`) en maak je eigen account aan met een sterk hoofdwachtwoord.
2. **2FA activeren:** Ga naar **Accountinstellingen → Beveiliging → Twee-staps-login** en koppel een authenticator-app.
3. **Open registraties uitschakelen:** Zet in `stacks/vaultwarden.yml` `SIGNUPS_ALLOWED=false` en herstart de container:
   ```bash
   docker compose up -d --force-recreate vaultwarden
   ```

### Fase 10 (Optioneel): Radarr & Sonarr Koppelen met Jellyfin

> [!NOTE]
> Optioneel kun je Radarr en Sonarr een melding laten sturen naar Jellyfin zodra nieuwe media zijn geïmporteerd.

1. **API-sleutels aanmaken:** Maak in Jellyfin onder **Settings → API-sleutels** aparte sleutels aan voor Radarr en Sonarr.
2. **Connect instellen:** Ga in Radarr en Sonarr naar **Connect → + → Jellyfin**, vul bij **Host** `service1_jellyfin` in en plak de bijbehorende **API Key**.

---

## Troubleshooting & Handige Commando's

### Authentik blueprint (`authenticatie.yml`) verschijnt niet of wordt niet toegepast

```bash
docker exec authentik_worker ls -la /blueprints/custom
docker exec authentik_worker head -n 30 /blueprints/custom/authenticatie.yml
docker compose up -d --force-recreate authentik-worker
docker logs authentik_worker --tail 50
```

Wis op de **Blauwdrukken**-pagina eventuele zoekfilters, klik op **Vernieuwen**, of test/importeer het bestand via de UI om exacte schema- of validatiefouten te zien.

### Jellyfin-configuratiemap herstellen bij schrijffouten

```bash
mkdir -p ./service1/jellyfin/config
sudo chown -R 1000:1000 ./service1/jellyfin/config
chmod -R 755 ./service1/jellyfin/config
docker logs service1_jellyfin --tail 40
```

### `.tar.gz`-archieven uitpakken

```bash
# In huidige map uitpakken
tar -xzvf bestand.tar.gz

# In specifieke doelmap uitpakken
tar -xzvf bestand.tar.gz -C ./doelmap
```