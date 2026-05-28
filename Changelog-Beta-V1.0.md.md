# Changelog – Beta Version 1.0.0

## Zweck
Diese Seite dokumentiert den aktuellen Stand für **Beta Version 1.0.0** des Panels.

Da die vorherige Dev-Version nicht offiziell veröffentlicht wurde, gilt **Beta Version 1.0.0** als erste öffentliche und offizielle Beta-Version. Der Changelog ist deshalb nicht als Vergleich zu einer alten öffentlichen Version zu verstehen, sondern als vollständige Auflistung des aktuell enthaltenen Funktionsumfangs.

## Inhaltsverzeichnis
- [Release-Hinweis](#release-hinweis)
- [Aktueller Funktionsumfang](#aktueller-funktionsumfang)
- [Systembereiche](#systembereiche)
- [Breaking Changes / Migration](#breaking-changes--migration)
- [Technischer Stand](#technischer-stand)
- [Letzte Aktualisierung](#letzte-aktualisierung)
- [Pflegehinweis](#pflegehinweis)

## Sprache
- Englisch: [Changelog (EN)](Changelog-Beta-V1.0-Pre.en.md)

---

## Release-Hinweis

- **Version:** Beta Version 1.0.0
- **Release-Art:** Erste offizielle öffentliche Beta-Version
- **Vorherige Dev-Version:** nicht offiziell veröffentlicht
- **Bedeutung:** Diese Version ist der Startpunkt für alle zukünftigen öffentlichen Changelogs.

---

# Aktueller Funktionsumfang

## 1) Core-Plattform

- Symfony-8-Core mit PHP `>=8.4`.
- Doctrine ORM und Doctrine Migrations integriert.
- Symfony Messenger für asynchrone Verarbeitung integriert.
- Monolog für strukturierte Logs integriert.
- Security-, Validator-, Form- und Twig-Komponenten integriert.
- Modulare Panel-Struktur als Grundlage für Hosting-, Gameserver-, Voice-, Mail-, DNS-, Datenbank- und Billing-Funktionen.
- Zentrale Fehlerbehandlung und Validierung für wichtige Systemabläufe.
- Grundlage für zukünftige stabile Releases geschaffen.

**Quellen:**
- `core/composer.json`
- `core/config/packages/monolog.yaml`
- `core/config/packages/messenger.yaml`

---

## 2) Logging & Fehlerdiagnose

- Eigene Monolog-Kanäle für verschiedene Systembereiche vorhanden.
- Konfigurierte Logkanäle unter anderem:
  - `files`
  - `update`
  - `setup`
  - main log
- Fehlerobjekte werden im Frontend normalisiert.
- Request-IDs werden im Gameserver-Frontend über `X-Request-ID` gesetzt.
- Fehlerausgaben enthalten strukturierte Informationen wie:
  - `error_code`
  - `message`
  - `request_id`
- Verbesserte Diagnose bei Installations-, Update-, Job- und API-Problemen.

**Quellen:**
- `core/config/packages/monolog.yaml`
- `core/public/js/gameserver/shared/apiClient.js`

---

## 3) Messenger, Jobs & Queue

- Asynchrone Nachrichtenverarbeitung über Symfony Messenger.
- Transporte `async` und `failed` sind konfiguriert.
- Retry-Strategie mit `max_retries: 3` und exponentiellem Backoff.
- Job-basierte Ausführung für reproduzierbare Serveraktionen.
- Grundlage für Installations-, Update-, Backup-, Restore-, DNS-, Mail-, Datenbank- und Instanzaktionen.
- Fehlerhafte Jobs können über den Failed-Transport nachvollzogen werden.
- Job- und Queue-Status sind für den Betrieb relevant und im Panel-/Dashboard-Konzept vorgesehen.

**Quelle:**
- `core/config/packages/messenger.yaml`

---

## 4) Laufzeitkonfiguration & Persistenz

- Datenbankzugang im Runtime-Betrieb wird aus verschlüsselter Konfigurationsdatei geladen.
- Standardpfad für die Datenbankkonfiguration: `var/easywi/db.json`.
- Produktionsbetrieb ist nicht ausschließlich auf ein statisches `DATABASE_URL` angewiesen.
- Setup-Bootstrap erzeugt bei Bedarf wichtige Umgebungswerte in `.env.local`.
- Automatisch erzeugte Werte umfassen unter anderem:
  - `APP_SECRET`
  - `APP_ENCRYPTION_KEYS`
  - `APP_ENCRYPTION_ACTIVE_KEY_ID`
- Verschlüsselungs- und Konfigurationsgrundlage für produktionsnahe Installationen vorbereitet.

**Quellen:**
- `core/src/Infrastructure/Config/DbConfigProvider.php`
- `core/config/packages/doctrine.yaml`
- `core/src/Module/Setup/Application/InstallEnvBootstrap.php`

---

## 5) Setup- und Installer-System

- Installer-Webflow unter `/install` implementiert.
- Installationsprüfung für Systemanforderungen vorhanden.
- Datenbankverbindung und Datenbankprivilegien werden im Installer geprüft.
- Initialisierung des Systems über den Installer vorbereitet.
- Admin- und Site-Daten können im Setup-Prozess angelegt werden.
- Setup-Bootstrap erzeugt benötigte Secrets und Verschlüsselungswerte.
- Grundlage für einfache Erstinstallation der Beta-Version.

**Quelle:**
- `core/src/Module/Setup/UI/Controller/InstallController.php`
- `core/src/Module/Setup/Application/InstallEnvBootstrap.php`

---

## 6) Update-System

- Update-System als eigener Systembereich vorbereitet.
- Eigener Logkanal `update` vorhanden.
- Deployment- und Update-Skripte führen Doctrine-Migrationen im Lifecycle aus.
- Update- und Recovery-Abläufe sind für den Betrieb vorgesehen.
- Systemmeldungen nach Updates sind im Dashboard-/Betriebskonzept vorgesehen.
- Grundlage für kontrollierte Panel-Updates geschaffen.
- Update-/Rollback-Szenarien sind als Standardprozess für neue Produktvorlagen vorgesehen.
- GitHub-Release-basierte Download- und Update-Logik ist für bestimmte Komponenten vorbereitet.
- TeamSpeak-6-Updatefunktion ist bereits integriert.

**Quellen:**
- `core/config/packages/monolog.yaml`
- `core/deploy/post-deploy.sh`
- `core/deploy/easywi-core-runner`

---

## 7) Recovery-System

- Recovery-Flow unter `/system/recovery/*` implementiert.
- Recovery-Status kann abgefragt werden.
- Recovery-Logs können genutzt werden.
- Migrationen können über den Recovery-Flow angestoßen werden.
- Rate Limiter und IP-Allowlist für Recovery-Funktionen vorgesehen.
- Grundlage für Wiederherstellung und Wartung nach fehlgeschlagenen Updates oder Migrationsproblemen.

**Quellen:**
- `core/src/Module/Core/UI/Controller/SystemRecoveryController.php`
- `core/config/services.yaml`

---

## 8) Modul- und Produktbereiche

Die Modul-Registry enthält folgende Bereiche:

- Web Hosting
- Mail
- DNS
- Game
- Teamspeak
- Teamspeak 6 Experimental
- TS Virtual Servers Experimental
- Billing

Damit sind die zentralen Produktbereiche für Hosting-, Gameserver-, Voice- und Abrechnungsfunktionen in der Beta-Version vorbereitet.

**Quelle:**
- `core/src/Module/Core/Application/ModuleRegistry.php`

---

## 9) API-Versionierung

- API-Versionierung per URL ist implementiert.
- Aktueller Standardpfad: `/api/v1/...`.
- Legacy-Routen unter `/api/...` existieren parallel zu v1-Routen.
- Mehrere Controller nutzen Legacy- und v1-Routen auf denselben Actions.
- Deprecation-Metadaten für Legacy-Routen sind vorbereitet.
- v1-Routen erhalten keine Legacy-Deprecation-Header.

**Quellen:**
- `core/src/Module/Teamspeak/UI/Controller/Api/Ts3InstanceApiController.php`
- `core/src/Module/Ports/UI/Controller/Api/PortPoolApiController.php`
- `core/src/Module/PanelCustomer/UI/Controller/Api/BackupApiController.php`
- `core/src/Module/Core/EventSubscriber/ApiDeprecationSubscriber.php`
- `core/tests/EventSubscriber/ApiDeprecationSubscriberTest.php`

---

## 10) Agent-v1-API

Folgende Agent-v1-Endpunkte sind implementiert:

- `/api/v1/agent/register`
- `/api/v1/agent/bootstrap`
- `/api/v1/agent/heartbeat`
- `/api/v1/agent/jobs`

Damit ist die Grundlage für Agent-Registrierung, Bootstrap, Heartbeats und Job-Abholung vorhanden.

**Quellen:**
- `core/src/Module/Nodes/UI/Controller/Agent/AgentRegistrationController.php`
- `core/src/Module/Nodes/UI/Controller/Agent/AgentBootstrapController.php`
- `core/src/Module/PanelCustomer/UI/Controller/Api/AgentApiController.php`

---

## 11) Agent-System

- Go-basierter Agent vorhanden.
- Agent-Konfiguration erfordert mindestens:
  - `agent_id`
  - `secret`
  - `api_url`
- Defaults für Polling, Heartbeat, Concurrency und File-Handling sind implementiert.
- Agenten dienen als Grundlage für automatisierte Serveraktionen.
- Agenten können für zentrale Aufgaben wie Instanzen, Dateien, Backups, DNS und Datenbanken genutzt werden.
- CI- und Release-Pipelines bauen Linux- und Windows-Binaries.
- Checksummen und Release-Assets werden für Agent-Releases erzeugt.

**Quellen:**
- `agent/internal/config/config.go`
- `.github/workflows/ci-agent.yml`
- `.github/workflows/release-agent.yml`

---

## 12) Nodes & Agentenverwaltung

- Node- und Agentenverwaltung als Betriebsbereich vorgesehen.
- Nodes können Rollen für verschiedene Aufgaben erhalten, unter anderem:
  - Game
  - Web
  - DNS
  - Mail
  - Datenbank
- Agent-API-URL und Agent-Token sind Bestandteil der Node-Kommunikation.
- Healthcheck- und Statusprüfung für Agenten vorgesehen.
- Grundlage für dezentrale Provisionierung über mehrere Nodes.
- Beispielaktionen zur Funktionsprüfung von Nodes vorgesehen.

---

## 13) Dashboard & Betriebsübersicht

- Dashboard als zentrale Einstiegsseite für Admins vorgesehen.
- Anzeige von Systemstatus, Agent-Status und Job-/Queue-Status vorgesehen.
- Systemmeldungen nach Updates können dort berücksichtigt werden.
- Dashboard dient als Grundlage für tägliche Admin-Prüfungen.
- Betriebsabläufe fokussieren auf:
  - Dashboard prüfen
  - Agentenstatus prüfen
  - Jobstatus prüfen
  - Fehlerlogs prüfen
  - Backups prüfen

---

## 14) Benutzer, Rollen & Rechte

- Benutzerverwaltung als Kernbestandteil des Panels vorgesehen.
- Rollen- und Rechtekonzept vorbereitet.
- Zugriffsebenen vorgesehen:
  - Admin
  - Support
  - Kunde
- Kunden sollen nur eigene Instanzen und Dienste verwalten.
- Support kann für Einsicht und begrenzte Aktionen genutzt werden.
- Admins verwalten globale Konfigurationen.
- API-Tokens mit klar definiertem Scope vorgesehen.
- Least-Privilege-Prinzip als Sicherheitsgrundlage vorgesehen.

---

## 15) Kundenbereich & Frontend

- Kundenbereich für eigene Dienste und Instanzen vorbereitet.
- Gameserver-Frontend ist in mehrere JavaScript-Apps aufgeteilt:
  - `overview`
  - `settings`
  - `tasks`
  - `backups`
  - `console`
  - `addons`
  - `reinstall`
  - `instances-list`
- Gemeinsamer API-Client normalisiert Fehlerobjekte.
- Request-IDs werden für bessere Nachvollziehbarkeit gesetzt.
- Grundlage für kundenbezogene Verwaltung von Gameservern, Backups, Addons und Reinstallationen.

**Quellen:**
- `core/public/js/gameserver/*.js`
- `core/public/js/gameserver/shared/apiClient.js`

---

## 16) Adminbereich

- Adminbereich für zentrale Systemverwaltung vorbereitet.
- Verwaltung von Nodes, Agenten, Kunden, Instanzen und Systembereichen vorgesehen.
- Detailansichten für wichtige Ressourcen vorhanden bzw. vorbereitet.
- Darstellung von Statuswerten, Jobs und Fehlern verbessert.
- Action-Buttons und Aktionsbezeichnungen überarbeitet.
- Deutsche Bezeichnungen wie `Starten`, `Stoppen` und `Neustart` gepflegt.

---

## 17) Gameserver-System

- Gameserver-Modul ist Bestandteil der Beta-Version.
- Gameserver-Instanzen können über das Panel verwaltet werden.
- Template-basierte Konfiguration für Spieleserver vorgesehen.
- SteamCMD-basierte Installationen werden unterstützt.
- Gameserver-Frontend enthält Bereiche für Übersicht, Einstellungen, Aufgaben, Backups, Konsole, Addons, Reinstall und Instanzliste.
- Aktionen für Gameserver sind vorbereitet, unter anderem:
  - Installieren
  - Starten
  - Stoppen
  - Neustarten
  - Reinstallieren
  - Backup
  - Restore
  - Addon-Verwaltung
- Verbesserte Behandlung von Installations- und Instanzpfaden.
- Relevante Pfadwerte:
  - `INSTANCE_DIR`
  - `INSTALL_DIR`
  - `GAME_DIR`
- Shared- und Non-Shared-Installationen werden berücksichtigt.
- Post-Installationsprüfungen erkennen falsche Installationspfade besser.
- Logging für Installations-, Start- und Pfadprobleme verbessert.
- Grundlage für standardisierte Gameserver-Bereitstellung geschaffen.

**Quellen:**
- `core/public/js/gameserver/*.js`
- `agent/cmd/agent/sniper.go`
- `agent/cmd/agent/instance.go`

---

## 18) Addons & Plugins

- Addon- und Plugin-Verwaltung für Instanzen vorbereitet.
- Normale Download-URLs werden unterstützt.
- GitHub-Latest-Release-Asset-URLs werden unterstützt.
- Unterstütztes Format:
  - `github://owner/repo/releases/latest?asset=...`
- GitHub-Release-Assets können automatisch zur echten Download-URL aufgelöst werden.
- Plugin-Download-URLs können dadurch ohne fest codierte Release-Dateinamen gepflegt werden.
- Admin-Plugin-Import akzeptiert normale URLs und GitHub-Latest-Release-URLs.
- Fehlerhafte GitHub-Asset-Auflösungen liefern saubere Fehler zurück.
- Grundlage für aktuellere und wartbarere Plugin-Installationen geschaffen.

**Quellen:**
- `GithubReleaseAssetUrlResolver`
- `CustomerInstanceActionApiController`
- `CustomerInstanceAddonsApiController`
- `AdminPluginCatalogController`
- `GameTemplateSeedCatalog`

---

## 19) TeamSpeak 3

- TeamSpeak-3-Modul ist Bestandteil der Beta-Version.
- TS3 ist als produktiv nutzbarer Voice-Bereich vorgesehen.
- TS3-Instanzverwaltung ist über API-Strukturen vorbereitet.
- Legacy- und v1-Routen für TS3-API sind vorhanden.
- TS3 ist in die allgemeine Instanz- und Systemstruktur eingebunden.
- Aktionen wie Starten, Stoppen, Neustarten und Verwalten sind als typische Instanzaktionen vorgesehen.
- Prüfung von Ports, DNS und Startparametern ist als Betriebsprozess vorgesehen.

**Quelle:**
- `core/src/Module/Teamspeak/UI/Controller/Api/Ts3InstanceApiController.php`

---

## 20) TeamSpeak 6

- TeamSpeak-6-Modul ist als experimenteller Bereich Bestandteil der Beta-Version.
- TeamSpeak-6-Node-Detailseite wurde überarbeitet.
- Anzeige der installierten Version vorhanden.
- Anzeige des letzten Update-Zeitpunkts vorgesehen.
- Update-Funktion für TeamSpeak-6-Nodes integriert.
- Update-Aktion weist darauf hin, dass der Node während des Updates kurz gestoppt werden kann.
- Letzte Jobs werden übersichtlicher dargestellt.
- Logs und Payloads können für Job-Diagnose eingesehen werden.
- Admin-Zugangsdaten werden strukturierter angezeigt.
- Copy-Buttons für Benutzername und Passwort ergänzt.
- TeamSpeak-6-Versionserkennung verbessert.
- Versionsnormalisierung entfernt Archiv-Endungen aus Versionsstrings.
- Unterstützung verschiedener Archivformate und Release-Dateinamen.
- GitHub-Release-Assets werden als echte Download-Quelle genutzt.
- Asset-Informationen wie Name, Größe, Release-Tag und URL können verarbeitet werden.
- Archivvalidierung erkennt fehlerhafte oder beschädigte Downloads besser.

**Quellen:**
- `TeamspeakVersionNormalizer`
- `Teamspeak6GithubUpdateProvider`
- `TeamspeakUpdateService`
- `UpdateResult`

---

## 21) TS Virtual Servers

- Bereich `TS Virtual Servers` ist als experimentelles Modul in der Modul-Registry vorhanden.
- Grundlage für spätere Verwaltung virtueller TeamSpeak-Server vorbereitet.
- Modul ist als experimentell zu betrachten.

**Quelle:**
- `core/src/Module/Core/Application/ModuleRegistry.php`

---

## 22) Webspace / Web Hosting

- Web-Hosting-Modul ist Bestandteil der Beta-Version.
- Webspace-Verwaltung ist als Produktbereich vorbereitet.
- VHost-Templates sind als standardisierbarer Betriebsbestandteil vorgesehen.
- PHP-Versionen können pro Angebot definiert werden.
- SSL/TLS ist standardmäßig als Hosting-Anforderung vorgesehen.
- Datei- und Konfigurationsoperationen können über Agenten-/Job-Strukturen abgebildet werden.
- Grundlage für kundenbezogene Webspace-Verwaltung geschaffen.
- Vorbereitung für automatisierte Webspace-Bereitstellung vorhanden.

**Quelle:**
- `core/src/Module/Core/Application/ModuleRegistry.php`

---

## 23) Mail-System

- Mail-Modul ist Bestandteil der Beta-Version.
- Mail-Domain-Verwaltung ist vorbereitet.
- Mailbox-Verwaltung ist vorbereitet.
- Mail-System ist als Teil der Hosting-Workflows vorgesehen.
- Einbindung mit DNS-Prozessen ist vorgesehen.
- Grundlage für kundenbezogene Mail-Verwaltung geschaffen.
- Automatisierte Mail-Aktionen können über Agenten- und Job-Systeme vorbereitet werden.

**Quelle:**
- `core/src/Module/Core/Application/ModuleRegistry.php`

---

## 24) DNS-System

- DNS-Modul ist Bestandteil der Beta-Version.
- DNS-Verwaltung ist als Hosting-Systembereich vorbereitet.
- DNS-Workflows können mit Webspace-, Mail- und Voice-Diensten verbunden werden.
- DNS-Prüfungen sind insbesondere für TeamSpeak- und Hostingdienste relevant.
- Grundlage für automatisierte DNS-Aktionen geschaffen.

**Quelle:**
- `core/src/Module/Core/Application/ModuleRegistry.php`

---

## 25) Datenbank-System

- Datenbank-Workflows sind Bestandteil der Beta-Version.
- MariaDB-Workflows sind vorgesehen.
- PostgreSQL-Workflows sind vorgesehen.
- Datenbankbezogene Aktionen können über Agenten und Jobs abgebildet werden.
- Rollen- und Ownership-Konzept für Datenbanken vorgesehen.
- Prüfung auf verwaiste Datenbanken vorgesehen.
- Prüfung auf überprovisionierte Rechte vorgesehen.
- Backup-Fähigkeit und Restore-Tests sind als Betriebsprozess vorgesehen.
- Bearbeitung von Datenbanktabellen und Zeilen vorbereitet.
- Primary-Key-Felder werden bei Updates korrekt behandelt und nicht unnötig als Fehler gewertet.
- Korrektur des `port_pools.node_id` Datenbankschemas enthalten.
- Datenbankmigrationen für Foreign Keys, Indexe und Spaltentypen ergänzt.

**Quellen:**
- `core/src/Module/Core/Application/DatabaseTableService.php`
- `core/src/Module/Ports/UI/Controller/Api/PortPoolApiController.php`
- Doctrine-Migrations im Core

---

## 26) Firewall & Port-Verwaltung

- Port-Verwaltung ist über den Ports-Bereich/API-Strukturen vorhanden.
- Port-Pools können über API-Strukturen verwaltet werden.
- `port_pools.node_id` wurde im Datenbankschema korrigiert.
- Foreign-Key- und Index-Strukturen für Port-Pools wurden bereinigt.
- Firewall-/Portfreigabe-Prozesse sind für Dienste wie Gameserver, TeamSpeak, Web, Mail und Datenbanken relevant.
- Prüfung von Ports ist als Betriebsprozess für TeamSpeak und andere Dienste vorgesehen.
- Grundlage für sichere Dienstfreigaben und portbasierte Zuweisungen geschaffen.

**Quellen:**
- `core/src/Module/Ports/UI/Controller/Api/PortPoolApiController.php`
- Migration `Version20260527140000`

---

## 27) Backup & Restore

- Backup- und Restore-Bereiche sind im Gameserver-Frontend vorhanden.
- Backups sind als Bestandteil von Instanz- und Betriebsprozessen vorgesehen.
- Restore-Tests sind als Betriebsprozess vorgesehen.
- Vor größeren Änderungen wird Snapshot oder Backup empfohlen.
- Datenbank-Backup-Fähigkeit und Restore-Test sind als Prüfpunkt vorgesehen.
- Grundlage für Recovery- und Rollback-Prozesse vorhanden.

**Quellen:**
- `core/public/js/gameserver/backups*.js`
- `core/src/Module/PanelCustomer/UI/Controller/Api/BackupApiController.php`

---

## 28) Billing, Rechnungen & Zahlungen

- Billing-Modul ist Bestandteil der Modul-Registry.
- Abrechnungsbereich ist als Produktbereich vorbereitet.
- Zahlungsanbieter können nach Testlauf aktiviert werden.
- Webhook-Überwachung für Zahlungsanbieter ist als Betriebsprozess vorgesehen.
- Support-Prozesskette für Zahlungen ist vorgesehen:
  - Zahlungseingang
  - Buchungsstatus
  - Provisionierung
- Grundlage für spätere produktive Billing- und Zahlungsprozesse geschaffen.

**Quelle:**
- `core/src/Module/Core/Application/ModuleRegistry.php`

---

## 29) Sicherheit

- Rollen- und Rechtekonzept als Sicherheitsgrundlage vorbereitet.
- API-Tokens mit definiertem Scope vorgesehen.
- Verschlüsselte Laufzeitkonfiguration für Datenbankzugang vorhanden.
- App-Secrets und Encryption-Keys werden über Setup-Bootstrap erzeugt.
- Recovery-System nutzt Rate Limiter und IP-Allowlist.
- SSL/TLS ist für Webspace/Hosting standardmäßig vorgesehen.
- Validierung von Download-URLs und externen Assets verbessert.
- Archivvalidierung reduziert Risiken durch fehlerhafte oder falsch ausgelieferte Downloads.
- Legacy-API-Nutzung wird über Deprecation-Metadaten kenntlich gemacht.

**Quellen:**
- `core/src/Infrastructure/Config/DbConfigProvider.php`
- `core/src/Module/Setup/Application/InstallEnvBootstrap.php`
- `core/src/Module/Core/UI/Controller/SystemRecoveryController.php`
- `core/config/services.yaml`

---

## 30) Übersetzungen

- Deutsche und englische Übersetzungen gepflegt.
- Übersetzungsschlüssel zwischen Deutsch und Englisch synchronisiert.
- Falsche oder doppelte Translation-Keys bereinigt.
- Neue Übersetzungsschlüssel für Admin-, TeamSpeak- und Aktionsbereiche ergänzt.
- Aktionsbezeichnungen im Deutschen korrigiert, unter anderem:
  - Starten
  - Stoppen
  - Neustart

**Quellen:**
- `core/translations/portal.de.yaml`
- `core/translations/portal.en.yaml`

---

## 31) Tests & Qualitätssicherung

- PHPUnit-Testbasis vorhanden und erweitert.
- Kompatibilität mit PHPUnit 12 verbessert.
- Symfony-HttpClient-Test-Mocks aktualisiert.
- Tests für API-Deprecation-Header vorhanden.
- Tests für Datenbank-Jobs stabilisiert.
- Tests für Datenbank-Zeilenbearbeitung angepasst.
- Tests für Reinstall-Payloads korrigiert.
- Tests für TeamSpeak-Versionserkennung und Archivvalidierung ergänzt.
- Tests für Gameserver-/SteamCMD-Pfadlogik ergänzt.
- Syntaxprüfungen für geänderte PHP-Dateien durchgeführt.
- CI-/Release-Workflows für Agent-Binaries vorhanden.

**Quellen:**
- `core/tests/EventSubscriber/ApiDeprecationSubscriberTest.php`
- `core/tests/Controller/DatabaseApiControllerJobsRouteTest.php`
- `core/tests/Controller/DatabaseRowEditControllerTest.php`
- `agent/cmd/agent/sniper_path_test.go`
- `.github/workflows/ci-agent.yml`
- `.github/workflows/release-agent.yml`

---

# Systembereiche

## Enthaltene Hauptbereiche in Beta Version 1.0.0

- Core-Plattform
- Setup-/Installer-System
- Update-System
- Recovery-System
- Dashboard und Betriebsübersicht
- Benutzer, Rollen und Rechte
- Adminbereich
- Kundenbereich
- API v1
- Legacy-API mit Deprecation-Hinweisen
- Agent-v1-API
- Go-Agent
- Nodes und Agentenverwaltung
- Job- und Queue-System
- Gameserver-System
- Addons und Plugins
- TeamSpeak 3
- TeamSpeak 6 Experimental
- TS Virtual Servers Experimental
- Webspace / Web Hosting
- Mail-System
- DNS-System
- Datenbank-System
- Firewall-/Port-Verwaltung
- Backup und Restore
- Billing / Rechnungen / Zahlungen
- Logging und Fehlerdiagnose
- Übersetzungen
- Tests und Qualitätssicherung

---

# Breaking Changes / Migration

## Legacy-API

- Legacy API Usage setzt Deprecation-Metadaten:
  - `Deprecation: true`
  - `Sunset: Wed, 31 Dec 2025 23:59:59 GMT`
- Betroffen sind `/api/*` außer `/api/v1/*` sowie weitere Legacy-Pfade wie `/agent/*` und `/mail-aliases*`.
- Tests bestätigen Deprecation-Header auf Legacy-Routen.
- Tests bestätigen, dass v1-Routen keine Legacy-Deprecation-Header erhalten.

**Quellen:**
- `core/src/Module/Core/EventSubscriber/ApiDeprecationSubscriber.php`
- `core/tests/EventSubscriber/ApiDeprecationSubscriberTest.php`

## Migrationen

- Deployment- und Update-Skripte führen Doctrine-Migrationen im Lifecycle aus.
- Datenbankschema-Korrekturen, unter anderem bei `port_pools.node_id`, sind Bestandteil der aktuellen Beta-Linie.
- Recovery-Flow kann Migrationen im Wartungs-/Fehlerfall triggern.

**Quellen:**
- `core/deploy/post-deploy.sh`
- `core/deploy/easywi-core-runner`
- `core/src/Module/Core/UI/Controller/SystemRecoveryController.php`

---

# Technischer Stand

- Repository-Version laut Datei `VERSION`: `1.0.0-alpha`.
- Öffentliche Zielbezeichnung dieses Changelogs: **Beta Version 1.0.0**.
- Feingranulares Mapping von jedem Feature zu einem konkreten Tag oder Release ist aus dem Code allein nicht vollständig ableitbar.
- Da die Dev-Version nicht offiziell veröffentlicht wurde, gilt Beta Version 1.0.0 als erste öffentliche Referenzversion.

---

# Letzte Aktualisierung

2026-05-28

---

# Pflegehinweis

Bei zukünftigen Änderungen sollte dieser Changelog wie folgt gepflegt werden:

1. Feature-, API- oder Infrastrukturänderung mergen.
2. Betroffenen Bereich in diesem Changelog aktualisieren.
3. Bei API-Änderungen zusätzlich `wiki/API-Versionierung.md` prüfen.
4. Bei Fehler- oder Response-Änderungen zusätzlich `wiki/Error-Handling.md` prüfen.
5. Bei Betriebsänderungen zusätzlich Admin-/Ops-Dokumentation aktualisieren.
6. Neue Versionen zukünftig als Änderung gegenüber **Beta Version 1.0.0** dokumentieren.
