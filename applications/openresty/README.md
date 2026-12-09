# OpenResty + CrowdSec Lua-Bouncer (`ghcr.io/uncharted311/openresty`)

Schneller, gehärteter Reverse Proxy auf Basis des minimalen **Upstream-Images `openresty/openresty:alpine`** (ohne `alpine-fat`-Build-Pakete wie `gcc`, `perl`, `luarocks` oder `curl`), kombiniert mit dem offiziellen **CrowdSec OpenResty Bouncer** (`crowdsecurity/cs-openresty-bouncer` + `crowdsecurity/lua-cs-bouncer`).

## Warum dieser eigene Build?

- **Minimal & gehärtet (`alpine` statt `alpine-fat`):** Im finalen Image landen weder Compiler, Perl, LuaRocks noch `gettext` – und die Standard-HTML-Dateien (`/usr/local/openresty/nginx/html/*`) sowie `default.conf` werden entfernt.
- **Keine Upstream-Verzögerung:** Basiert direkt auf `docker.io/openresty/openresty:1.31.9.1-alpine` und zieht beim Build `apk upgrade --no-cache` für aktuelle Alpine-/OpenSSL-Patches.
- **Offizieller CrowdSec-Code:** Es werden exakt die offiziellen Dateien aus `crowdsecurity/cs-openresty-bouncer` und `crowdsecurity/lua-cs-bouncer` eingebunden – kein Community-Fork.
- **Multi-Arch:** Automatisch gebaut für `linux/amd64` und `linux/arm64`.
- **Getrennte WAF-Signaturen:** Die eigentlichen AppSec-/CVE-Regeln liegen im separaten `crowdsec`-Container und aktualisieren sich unabhängig über den CrowdSec Hub.

---

## Wichtige Umgebungsvariablen

| Variable | Beschreibung | Beispielwert |
| :--- | :--- | :--- |
| `API_URL` | URL der CrowdSec Local API (LAPI) | `https://crowdsec.example.com:8443` |
| `API_KEY` | Registrierter CrowdSec-Bouncer-Key | `<CROWDSEC_BOUNCER_KEY>` |
| `MODE` | Bouncer-Modus (`stream` oder `live`) | `stream` |
| `BOUNCING_ON_TYPE` | Entscheidungen, auf die reagiert wird (`all`, `ban`, `captcha`) | `ban` |
| `APPSEC_URL` | Endpunkt der CrowdSec AppSec WAF-Engine | `http://crowdsec:7422` |
| `APPSEC_FAILURE_ACTION` | Verhalten bei nicht erreichbarer AppSec (`deny` oder `passthrough`) | `deny` |
| `APPSEC_CONNECT_TIMEOUT` | AppSec Connect-Timeout in ms | `200` |
| `APPSEC_SEND_TIMEOUT` | AppSec Send-Timeout in ms | `200` |
| `APPSEC_PROCESS_TIMEOUT` | AppSec Process-Timeout in ms | `1500` |
| `BAN_TEMPLATE_PATH` | Pfad zur eigenen HTML-Sperrseite im Container | `/etc/nginx/sites/ban.html` |
| `RET_CODE` | HTTP-Statuscode bei geblockten Requests | `403` |
| `SSL_CERTS_PATH` | CA-Bundle für HTTPS-Aufrufe durch Lua | `/etc/ssl/certs/ca-certificates.crt` |

---

## Wichtige Hinweise zur `nginx.conf`

Das Image generiert beim Build `/etc/nginx/conf.d/crowdsec_openresty.conf` (inkl. `resolver local=on ipv6=off;` und `lua_ssl_trusted_certificate /etc/ssl/certs/ca-certificates.crt;`).

Wenn eine eigene `nginx.conf` nach `/usr/local/openresty/nginx/conf/nginx.conf` gemountet wird:
1. Im `http {}`-Block `include /etc/nginx/conf.d/crowdsec_openresty.conf;` einbinden.
2. **Kein** zweites `resolver` oder `lua_ssl_trusted_certificate` in `nginx.conf` definieren (würde sonst zu `duplicate`-Fehlern führen).
3. Für HTTPS-LAPI-Endpunkte mit Let's Encrypt Intermediate-Chain `lua_ssl_verify_depth 3;` setzen (Standardwert in OpenResty ist `1`).

---

## Beispiel (`docker-compose.yml`)

```yaml
services:
  openresty:
    image: ghcr.io/uncharted311/openresty:1.31.9.1-202612081530
    container_name: openresty
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    environment:
      - TZ=Europe/Berlin
      - API_URL=${CROWDSEC_LAPI_URL}
      - API_KEY=${CROWDSEC_BOUNCER_KEY}
      - MODE=stream
      - BOUNCING_ON_TYPE=ban
      - APPSEC_URL=http://crowdsec:7422
      - APPSEC_FAILURE_ACTION=deny
      - BAN_TEMPLATE_PATH=/etc/nginx/sites/ban.html
      - RET_CODE=403
      - SSL_CERTS_PATH=/etc/ssl/certs/ca-certificates.crt
    volumes:
      - /opt/docker/openresty/nginx.conf:/usr/local/openresty/nginx/conf/nginx.conf:ro
      - /opt/docker/openresty/includes:/etc/nginx/includes:ro
      - /opt/docker/openresty/sites:/etc/nginx/sites:ro
      - /opt/docker/openresty/sites-enabled:/etc/nginx/sites-enabled:ro
      - /opt/docker/certbot/certs:/etc/letsencrypt:ro
```
