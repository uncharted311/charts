# uncharted311/charts

Zentrales Repository für selbst gebaute, gehärtete Container-Images und global nutzbare DNS-Blocklisten.

## Inhalt

| Bereich | Beschreibung | Details |
| :--- | :--- | :--- |
| **[applications/](applications/README.md)** | Autarke Dockerfiles für Multi-Arch Container-Images (`ghcr.io/uncharted311/*`) | [applications/README.md](applications/README.md) |
| **[dns-lists/](dns-lists/README.md)** | Global gehostete Block- und Filterlisten (z. B. für Technitium DNS, Pi-hole, AdGuard Home) | [dns-lists/README.md](dns-lists/README.md) |
| **.github/workflows/** | Automatische Multi-Arch-Builds (`amd64`/`arm64`), 4h-Security-Check & Renovate | CI/CD |

---

## Container-Images (`ghcr.io/uncharted311/*`)

Alle Images unter [`applications/`](applications/README.md) werden automatisch durch GitHub Actions gebaut und in die **GitHub Container Registry (GHCR)** gepusht:

- **[`ghcr.io/uncharted311/openresty`](applications/openresty/README.md)** – Upstream `openresty/openresty` (Alpine-fat) kombiniert mit dem offiziellen CrowdSec OpenResty Lua-Bouncer & AppSec WAF-Support (`crowdsecurity/cs-openresty-bouncer`).

### Tagging- & Update-Konzept

Jeder Build veröffentlicht drei Tags:
- **Laufendes Tag (empfohlen für GitOps / Renovate):** `<basisversion>-<YYYYMMDDHHMM>` (z. B. `1.31.9.1-202612081455`)
- **Basisversions-Tag:** `<basisversion>` (z. B. `1.31.9.1`)
- **Rolling Tag:** `latest`

Damit Sicherheitsupdates für Alpine, OpenSSL und Upstream-Basis-Images innerhalb weniger Stunden und ohne unnötige Leer-Builds ankommen:
1. **Renovate** prüft alle 4 Stunden (`cron: 0 */4 * * *`) auf neue Upstream-Images (`FROM`), `# renovate:`-`ARG`s und GitHub Actions und merged Patch-/Minor-Updates automatisch.
2. **Smart-Rebuild alle 4 Stunden** (`.github/workflows/build-images.yml`, `cron: 0 */4 * * *`): Prüft zunächst ohne Build, ob sich der Upstream-Base-Image-Digest geändert hat oder im Container neue OS-/Security-Paketupdates (`apk` / `apt`) vorliegen. Nur wenn tatsächlich eine Änderung existiert (oder bei einem Push auf `main`), wird mit `--no-cache` und `apk upgrade --no-cache` ein neues laufendes Tag gebaut.

---

## DNS-Blocklisten

Die in [`dns-lists/`](dns-lists/README.md) gepflegten DNS-Blocklisten können global per GitHub-Raw-URL eingebunden werden (z. B. in Technitium DNS über `Block List URLs`, Pi-hole oder AdGuard Home):

```text
https://raw.githubusercontent.com/uncharted311/charts/main/dns-lists/<dateiname>
```

> Hinweis: Änderungen an Blocklisten greifen nach jedem Push automatisch für alle angebundenen DNS-Instanzen beim nächsten Listen-Refresh.

---

## Repository-Setup & Betrieb

1. **Secrets für Renovate** (*Settings → Secrets and variables → Actions*):
   - `BOT_APP_ID`
   - `BOT_APP_PRIVATE_KEY`
2. **GHCR-Berechtigungen** (*Settings → Actions → General → Workflow permissions*): `Read and write permissions` (oder `packages: write` im Workflow).
3. **Sichtbarkeit von neuen Packages:** Neu erzeugte Pakete unter `ghcr.io/uncharted311/*` ggf. einmalig in den jeweiligen **Package settings → Change visibility → Public** freischalten, damit Server ohne Registry-Login pullen können.
