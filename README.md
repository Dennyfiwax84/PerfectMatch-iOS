# Perfect Match – unsignierte IPA

Dieses Projekt öffnet https://perfectmatch.figma.site/ in einer nativen iOS-WKWebView.

## Build

Der Build läuft über GitHub Actions auf einem macOS-Runner. Das Ergebnis ist eine **unsignierte IPA**, die vor der Installation auf einem iPhone mit einem gültigen Zertifikat signiert werden muss.

1. Repository auf GitHub erstellen.
2. Alle Dateien dieses Ordners hochladen.
3. Unter **Actions** den Workflow **Build unsigned IPA** öffnen.
4. **Run workflow** auswählen.
5. Nach erfolgreichem Build das Artefakt **PerfectMatch-unsigned-IPA** herunterladen.
6. ZIP entpacken. Darin liegt `PerfectMatch-unsigned.ipa`.
