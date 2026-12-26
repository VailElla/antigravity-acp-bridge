<p align="center">
  <a href="./README.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <a href="./README.ko.md">한국어</a><br>
  <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <a href="./README.fr.md">Français</a> &nbsp;·&nbsp; <strong>Deutsch</strong> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português</a>
</p>

# Antigravity ACP bridge

Ein lokaler Adapter zwischen einem OpenAI Responses-kompatiblen Client und einer bestehenden Google Antigravity-ACP-Installation. Es handelt sich um ein eigenständiges Projekt, nicht um ein offizielles Produkt von Google oder OpenAI. Sie stellen das upstream-Exekutivprogramm, Ihr eigenes autorisiertes Login und ein lokal erzeugtes Bridge-Token bereit; dieses Repository enthält keine Exekutivprogramme, Accountkonteninformationen, Abonnements oder private Einstellungen.

```text
Codex / Responses client -> loopback HTTP bridge -> isolated agy ACP -> upstream
                                  |
                                  +-> client-side tool requests (when enabled)
```

Der Bridge unterstützt Streaming- und Nicht-Streaming-Antwortanfragen, eine Liste von Modellen, Clientseitige-Toolaufrufe, Bild-Duplizierungsvermeidung und Kontext-Kompression. Wenn der Textbudget von ACP überschritten wird, priorisiert er die erste Aufgabe, die neueste Benutzernachricht und die aktuelle Historie und markiert weggelassenes Inhalt. Er lehnt eine überdimensionierte neueste Benutzernachricht ab und löscht sie nicht einfach stillschweigend. Er erkennt außerdem eine spezifische ACP-Unterbrechung und kann innerhalb des bestehenden Fristendatums einmal erneut versuchen. Bei langsamen gestreamten Anfragen emittiert er `response.in_progress`-Events, um kompatible Clients verbunden zu halten; diese Events garantieren keinen Fortschritt am Upstream.

## Sicherheitsgrenzen

- Der HTTP-Listener akzeptiert nur Loopback-Adressen und erfordert für Modellendpunkte einen Bearer-Token. Andere Prozesse mit diesem Token können ihn verwenden.
- Ein erwarteter SHA-512-Pin legt die konfigurierte `agy`-Ausführung fest. Ein Hash beweist nur die Identität gegenüber dem bereitgestellten Digest; überprüfen Sie die Ausführung und den Digest mit einer vertrauenswürdigen Quelle **vor** der Einrichtung.
- Der ACP-Runtime ist isoliert; native ACP-Tools sind deaktiviert, Berechtigungsanfragen werden abgebrochen, und native Tool-Call-Updates brechen die Anfrage ab. Clientseitige Tools können weiterhin unter den eigenen Berechtigungen des Clients ausgeführt werden.
- Konten, Rate-Limits, Verfügbarkeit, regionale Zugriffsberechtigungen und zulässiger Gebrauch werden vom upstream-Anbieter festgelegt. Dieses Projekt kann sie nicht garantieren.

Sehen Sie sich [Sicherheitshinweise](docs/security.md) sowie die optionalen [SSH- und Netzwerkdesign-Informationen](docs/ssh-and-network.md) an, bevor Sie den Remote-Zugriff aktivieren.

## Schnellstart

Anforderungen: Python 3.9 oder neuer, ein funktionierendes Antigravity-ACP-Exekutierbares Programm und ein autorisierter Native-Zugang. Modell-IDs sind nur verfügbar, wenn sie von Ihrem upstream-Konto angeboten werden. Für die Brücke sind keine Python-Pakete erforderlich.

1. Überprüfen Sie das upstream-Binary und erhalten Sie dessen erwarteten SHA-512 von einer vertrauenswürdigen Quelle. Erstellen Sie dann ein **neues** privates Verzeichnis (bestehende Pfade werden niemals überschrieben):

   ```sh
   python3 bootstrap.py --agy /path/to/verified/agy \
     --sha512 YOUR_VERIFIED_SHA512 --client-version YOUR_CLIENT_VERSION
   ```

Auf Windows führen Sie den entsprechenden Befehl in PowerShell mit `py -3` und dem Pfad zu `agy.exe` aus. Um einen neuen Ort auszuwählen, fügen Sie `--root /path/to/new-dir` hinzu. Der Skript liefert den Konfigurationspfad aus, aber liefert das generierte Token niemals aus.

2. Die Bridge mit diesem Pfad überprüfen und starten:

   ```sh
   python3 antigravity_acp_bridge.py --config /path/to/new-dir/bridge_config.json --check-only
   python3 antigravity_acp_bridge.py --config /path/to/new-dir/bridge_config.json
   ```

Quellpfade, die Leerzeichen enthalten. Die Standard-URL ist `http://127.0.0.1:18045`;    `GET /health` ist nicht authentifiziert, während `/v1/models` und `/v1/responses`    das Token aus `auth_token.txt` erfordern. Halten Sie das Konfigurationsverzeichnis privat.

3. Verbinden Sie den Responses-Klienten über `http://127.0.0.1:18045/v1` und das Bearer-Token. Ein isoliertes Codex-Beispiel befindet sich in [docs/codex.md](docs/codex.md). Der optionalen CC-Switch-Helfer kann lokale Providerdaten ändern; überprüfen und sichern Sie Ihre Konfiguration, bevor Sie seine Aktivierungsbefehle verwenden.

## Tests

```sh
python3 -B -m unittest -v test_bootstrap.py test_antigravity_acp_bridge.py
```

Die Tests verwenden ein Mock-ACP-Exekutierbares Programm und einen Loopback-HTTP-Server; sie benötigen keinen upstream Login. Windows verwendet `py -3 -B -m unittest ...`. Der optionale Router-Guard verfügt über eine separate, isolierte Test-Suite, die in seinem Verzeichnis beschrieben ist.

## Einschränkungen

Der Adapter ist eine Implementierung eines Teilsubsets und kein vollständiger Responses-API. Die Verfügbarkeit von Modellen und das Verhalten von ACP können sich ändern. Das Bildverlauf ist innerhalb eines Budgets von 20 MiB dedupliziert; weggelassene Bilder sind im Kontext markiert. Der Anfragekörper ist auf 64 MiB begrenzt. Der lange Textverlauf wird vor dem Senden reduziert, sodass ein Modell für ältere Details möglicherweise eine neue Zusammenfassung oder Dateilreference benötigt. Der in RAM gespeicherte Cache `previous_response_id` ist pro-Prozess lokal und überdauert keinen Neustart.

Das ACP-Exekutivprogramm upstream und dieses Bridge kommen ohne Versprechen auf Produktionsunterstützung. Überprüfen Sie Änderungen, schützen Sie lokale Dateien und verwenden Sie einen separaten Arbeitsbereich, bevor Sie mit einer bestehenden Installation integrieren.
