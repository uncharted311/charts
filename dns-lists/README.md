# DNS-Block- & Filterlisten (`dns-lists`)

Dieses Verzeichnis enthält global gepflegte DNS-Blocklisten (und ggf. Allowlisten), die zentral über GitHub Raw-URLs auf mehreren DNS-Servern gleichzeitig eingebunden werden können.

## Einbindung per Raw-URL

Jede Listen-Datei in diesem Ordner ist direkt über folgende URL abrufbar:

```text
https://raw.githubusercontent.com/uncharted311/charts/main/dns-lists/<dateiname>
```

### Verwendung je DNS-Server

- **Technitium DNS Server:**
  Unter **Settings → Blocking → Block List URLs** (bzw. `DNS_SERVER_BLOCK_LIST_URLS`) die entsprechende Raw-URL eintragen und das Update-Intervall nach Bedarf konfigurieren.
- **Pi-hole:**
  Unter **Lists / Adlists** die Raw-URL hinzufügen und anschließend `pihole -g` (Gravity Update) ausführen.
- **AdGuard Home:**
  Unter **Filters → DNS blocklists → Add blocklist** die Raw-URL als benutzerdefinierte Liste einbinden.

---

## Format & Pflegehinweise

- **Syntax:** Ein Domain-Eintrag pro Zeile (`example.com` oder Hosts-/ABP-Format, je nach verwendeter DNS-Engine); Kommentare beginnen mit `#`.
- **Idempotente Updates:** Nach jedem Push auf `main` steht die aktualisierte Liste sofort unter der jeweiligen Raw-URL für alle verbundenen DNS-Instanzen bereit.
- **Keine doppelten Leerzeichen/CRLF:** Dateien sauber mit Unix-Zeilenenden (`LF`) pflegen, damit Parser auf Linux-/Container-basierten DNS-Servern fehlerfrei einlesen.
