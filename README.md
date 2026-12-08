# Charts & Custom Container Builds

Dieses Verzeichnis ist als autarkes Template für das Repository `https://github.com/uncharted311/charts` vorbereitet.

## Übernahme nach `uncharted311/charts`
1. Den gesamten Inhalt von `charts/` (inkl. `.github/`, `.renovaterc.json5`, `.yamllint`, `applications/`) in das Root-Verzeichnis von `uncharted311/charts` kopieren und pushen.
2. In den Repository-Einstellungen von `uncharted311/charts` unter **Settings → Secrets and variables → Actions** (analog zu `home-ops`) folgende Secrets hinterlegen, damit der Renovate-Workflow PRs erstellen/automergen darf:
   - `BOT_APP_ID`
   - `BOT_APP_PRIVATE_KEY`
3. Unter **Settings → Actions → General → Workflow permissions** sicherstellen, dass **Read and write permissions** (oder `packages: write` im Workflow) aktiv ist.
4. Falls `ghcr.io/uncharted311/openresty` öffentlich pullbar sein soll (damit `proxy` ohne `docker login` pullen kann), nach dem ersten Lauf im GitHub-Package **Package settings → Change visibility → Public** setzen.

## Automatisches Tagging & Updates
- `.github/workflows/build-images.yml` erkennt automatisch jeden Ordner `applications/<app>/Dockerfile`.
- Jeder Build erzeugt:
  - Laufendes Tag: `ghcr.io/uncharted311/<app>:<basisversion>-<YYYYMMDDHHMM>` (z. B. `1.31.9.1-202612081545`)
  - Basis-Tag: `ghcr.io/uncharted311/<app>:<basisversion>`
  - `:latest`
- Ein täglicher Cron (`03:00 UTC`) baut alle Apps mit `--no-cache` und `apk upgrade --no-cache` neu, sodass auch Alpine-/OpenSSL-CVEs ohne neuen Upstream-Release-Tag sofort in einem neuen laufenden Tag landen.
- `.renovaterc.json5` aktualisiert `FROM`-Images, `# renovate:`-`ARG`s und GitHub Actions automatisch per Automerge (Patch/Minor/Digest).

## Weitere Applications ergänzen
Einfach `applications/<neue-app>/Dockerfile` anlegen (optional mit `image.env` für `IMAGE_NAME` und `PLATFORMS`, Default: `<neue-app>` + `linux/amd64,linux/arm64`). Der Build-Workflow nimmt sie ohne Workflow-Anpassung automatisch mit auf.

## Umstellung in `home-ops` nach dem ersten Build
Sobald das erste Tag (z. B. `1.31.9.1-202612081545`) unter `ghcr.io/uncharted311/openresty` veröffentlicht ist, in `applications/proxy/docker-compose.yml` beim Service `openresty` den `build:`-Block durch das Image ersetzen:

```yaml
  openresty:
    image: ghcr.io/uncharted311/openresty:1.31.9.1-202612081545
```
