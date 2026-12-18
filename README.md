# ithoWifi für eHive One

Die eHive-App zeigt die Luftwege und Sensordaten der Itho Daalderop HRU 200 ECO E RFT mit NRG.Watch-Platine und [ithowifi-Firmware](https://github.com/arjenhiemstra/ithowifi). Sie nutzt die REST API v2 und PWM2I2C. Dieses Paket installiert die App auf dem eHive One. Die Firmware der WLAN-Platine bleibt unverändert.

## Neu in RC 3

Der Trend ist in die bestehende Navigation eingebettet. Übersicht, Sensoren, Trends und Logik bleiben auch auf dem Smartphone direkt erreichbar. Die separate Ansichtsumschaltung und die Sankey-Schaltfläche entfallen. Die animierten Luftwege stehen weiterhin in der Übersicht.

## Vorabversion installieren

Die [Vorabversion 0.1.2-rc.3](https://github.com/ehive-dev/ithoWifi-releases/releases/tag/v0.1.2-rc.3) ist für eHive One mit ARM64, SmartHub und eHive Node 24 vorgesehen. Für die Erstinstallation den Installer auf dem eHive One herunterladen und den Paketplan prüfen.

```bash
curl -fsSL https://raw.githubusercontent.com/ehive-dev/ithoWifi-releases/main/install.sh -o /tmp/ithowifi-install.sh
sudo bash /tmp/ithowifi-install.sh --check --tag v0.1.2-rc.3
```

Nach erfolgreicher Prüfung installieren.

```bash
sudo bash /tmp/ithowifi-install.sh --tag v0.1.2-rc.3
```

Für die jeweils neueste Vorabversion gibt es die Option `--pre`. Ohne Versionsangabe sucht der Installer nach einer stabilen Veröffentlichung. Nach der Installation registriert das Paket die App in SmartHub unter **Werkzeuge**. Für bereits lokal installierte Testpakete muss das Vorgängerpaket für die Rücksicherung vorliegen oder `dpkg-repack` verfügbar sein.

## Einrichtung

1. **ithoWifi → Übersicht → Gerät** öffnen und die private IPv4-Adresse der WLAN-Platine eintragen. Das Gerät muss im lokalen Netz erreichbar sein. Bei aktivierter API-Anmeldung die Werte `ITHO_HOST`, `ITHO_USER` und `ITHO_PASSWORD` in der geschützten Datei `/etc/default/ithowifi` setzen und den Dienst neu starten.
2. Die Sensorzuordnung in der Luftstromansicht prüfen. Wenn die HRU keine eigene Ablufttemperatur meldet, verwendet die App den separaten Fühler als Abluftquelle. Die Zuordnung lässt sich am Luftanschluss prüfen. Ist der Einbauort anders, die Zuordnung am Anschluss **Abluft vor WRG** ausschalten. Eine geschätzte Zulufttemperatur ist gekennzeichnet und geht weder in die Regelung noch in die Messhistorie ein.
3. Unter **Trends** die gewünschten Messreihen auswählen. Die App speichert bis zu sieben Tage lokal und exportiert Ausschnitte als CSV.
4. Unter **Logik** bei Bedarf die Kennlinie anpassen oder Timer für 10, 20 und 30 Minuten einrichten. Einzeltermine und wöchentliche Termine verwenden die Zeitzone Europe/Berlin. Die Feuchteregelung ist bei Erstinstallation aus und der Kalender leer. Timer haben Vorrang. Eine frühere höhere Regelvorgabe kann bis zu zwei Minuten nachwirken.

## Betrieb

Nur in einem vertrauenswürdigen Netz einsetzen. Wer auf die App zugreifen kann, kann die Lüftung bedienen. Der Dienst lauscht lokal auf Port 3039. Messdaten, Einstellungen und Termine liegen unter `/var/lib/ithowifi`. Die Regelung benötigt den laufenden Dienst. Ein bereits gestarteter Platinentimer läuft selbstständig ab.

Die App nutzt Apache ECharts. Die zugehörigen Lizenztexte sind im Paket unter `/opt/ithowifi/public/vendor/echarts` enthalten.
