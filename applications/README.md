# Applications (Container-Builds)

Dieses Verzeichnis enthält alle Container-Definitionen, die automatisch nach `ghcr.io/uncharted311/<app>` gebaut werden.

## Verfügbare Images

| App | Image | Basis | Zweck | Doku |
| :--- | :--- | :--- | :--- | :--- |
| `openresty` | `ghcr.io/uncharted311/openresty` | `openresty/openresty:alpine-fat` | Reverse Proxy mit offiziellem CrowdSec Lua-Bouncer & AppSec WAF | [openresty/README.md](openresty/README.md) |

---

## Aufbau einer Application

Jeder Unterordner unter `applications/<name>/` wird vom Workflow `.github/workflows/build-images.yml` automatisch erkannt, sobald dort ein `Dockerfile` liegt:

```text
applications/<name>/
├── Dockerfile     # Pflicht: Multi-Stage-Build empfohlen; finale FROM-Zeile bestimmt <basisversion>
├── image.env      # Optional: überschreibt IMAGE_NAME und PLATFORMS
└── README.md      # Dokumentation & Konfiguration
```

### Optionale `image.env`

```env
IMAGE_NAME=openresty
PLATFORMS=linux/amd64,linux/arm64
```

- **`IMAGE_NAME`**: Zielname unter `ghcr.io/uncharted311/<IMAGE_NAME>` (Default: Ordnername `<name>`).
- **`PLATFORMS`**: Zielarchitekturen für Buildx (Default: `linux/amd64,linux/arm64`).

---

## Neue Application hinzufügen

1. Verzeichnis `applications/<neue-app>/` mit `Dockerfile` (sowie optional `image.env` und `README.md`) anlegen.
2. Für nicht im `FROM` stehende Versionen (z. B. `ARG`-Pins) eine `# renovate:`-Annotation vor das `ARG` setzen, damit Renovate diese automatisch mit aktualisiert:
   ```dockerfile
   # renovate: datasource=github-releases depName=<org>/<repo>
   ARG TOOL_VERSION=v1.0.0
   ```
3. Auf `main` pushen (oder manuell per **Actions → Build & Publish Container Images → Run workflow** auslösen).
4. Bei neuem Package auf GitHub die Sichtbarkeit in den **Package settings** bei Bedarf auf `Public` umstellen.
