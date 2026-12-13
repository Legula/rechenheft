# Stimme „Martin“ (Kokoro) für das Rechenheft

„Martin“ ist eine deutsche Kokoro-82M-Stimme als ONNX-Modell
([Godelaune/Kokoro-82M-ONNX-German-Martin](https://huggingface.co/Godelaune/Kokoro-82M-ONNX-German-Martin), Lizenz Apache 2.0).
Sie läuft ohne PyTorch in einem eigenen kleinen Container und spricht über eine OpenAI-kompatible Schnittstelle
(`POST /v1/audio/speech`, Antwort WAV, 24 kHz). Das Rechenheft (`sprich.php`) schickt jeden Satz dorthin und
speichert das Ergebnis zwischen. Antwortet der Container nicht, liest Piper (Thorsten) vor, und hat auch die
Synology keine Stimme, das Gerät selbst (falls es eine deutsche Stimme hat).

## Einrichten auf der Synology (einmalig, ca. 10 Minuten)

1. In File Station einen Ordner `docker/kokoro-martin` anlegen und die Dateien `Dockerfile` und
   `docker-compose.yml` aus diesem Ordner hineinlegen.
2. Container Manager → **Projekt** → **Erstellen**: Name `kokoro-martin`, Pfad `docker/kokoro-martin`,
   Quelle „Vorhandene docker-compose.yml verwenden“ → Weiter → Fertig.
   Beim ersten Start baut die Synology das Image und lädt dabei rund 330 MB von huggingface.co
   (Modell) und pypi.org (Programme). Das dauert je nach Leitung 5 bis 15 Minuten.
3. Test im Browser am Laptop: `http://<IP-der-Synology>:8881/v1/audio/voices` zeigt `{"voices":["martin"]}`.
4. Im Rechenheft-Projekt die neue `docker-compose.yml` einspielen (sie enthält `KOKORO_URL` und
   `extra_hosts`) und das Projekt einmal **neu erstellen**. `sprich.php` und `index.html` mitkopieren.
5. Elternbereich → **Hausaufgabenhilfe → Vorlesen → Synology-Stimme**: „Martin (Kokoro)“ wählen und
   „Anhören“. Wer dort noch nie eine Stimme gewählt hat, bekommt Martin automatisch, sobald der Container läuft.

Findet das Rechenheft den Container nicht (Hinweis „Container nicht erreichbar“), in der
`docker-compose.yml` des Rechenhefts `KOKORO_URL` auf die Adresse der Synology setzen,
z. B. `http://192.168.178.20:8881`, und das Projekt neu erstellen.

## Hinweise

- Speicher: ein Arbeiter (`KOKORO_WORKERS: "1"`) braucht nach Angaben des Modell-Autors weniger RAM als zwei;
  eine genaue Zahl nennt er nicht. `mem_limit` begrenzt den Container auf 1,5 GB.
- Tempo: Das Modell empfiehlt 1,125. Der Tempo-Regler der App wird damit multipliziert
  (Standard 90 % → 1,01). Anders einstellbar mit `KOKORO_TEMPO` im Rechenheft-Projekt.
- Der erste Satz dauert auf einer Synology ein paar Sekunden, danach kommt er aus dem Zwischenspeicher.
- Port 8881 nur im Heimnetz nutzen, nie ins Internet freigeben.
- Fester Stand: In `Dockerfile` bei `HF_REV` eine Commit-Kennung von Hugging Face eintragen, dann baut das
  Image immer denselben Stand, auch wenn der Autor das Repo ändert.
- Derselbe Container kann auch andere Programme im Heimnetz bedienen (OpenAI-kompatibel, Stimme `martin`).
