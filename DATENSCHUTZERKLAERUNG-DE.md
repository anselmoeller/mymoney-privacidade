# Datenschutzerklärung — Paz Financeira 3.0.0

Stand: 16. Dezember 2026

## Wo sind meine Daten?

Die Einträge bleiben auf dem Gerät. Lokale Synchronisierung ist optional. Wechselkurse, Sprachdienste des Systems, Werbung und andere Onlinefunktionen können das Internet nutzen. Die Verfügbarkeit hängt von Plattform und Berechtigungen ab.

## Was passiert bei einer Spende?

Pix-Spenden sind freiwillig. Prüfen Sie den Empfänger in Ihrer Banking-App. Ihr Finanzinstitut verarbeitet die Zahlung nach seinen eigenen Richtlinien. Spenden entfernen keine Werbung und schalten keine Funktionen frei.

## Lokale Synchronisierung

Die freiwillige Synchronisierung verbindet autorisierte Android-Geräte (ab 10) und Windows im selben privaten Netzwerk. Windows ist der Host. Die Kopplung verarbeitet Zugangsdaten, Verbindungs- und Datenbankkennungen, lokale IP und Port, Zertifikatfingerabdruck, Hashes, Austauschstatus und Konfliktinformationen; TLS 1.3 prüft das gekoppelte Zertifikat. Kompatible Finanzdaten, Notizen, Aufgaben und Aufnahmen können abhängig von ausgehandelten Fähigkeiten, Berechtigungen, verfügbaren Dateien und Größenlimits übertragen werden. Automatisierung hängt von Zustand und Verfügbarkeit der Apps ab. Kein Synchronisierungsserver des Entwicklers wird verwendet. Widerruf verhindert künftigen Austausch, löscht aber keine erhaltenen Kopien. PIN und Pro-Lizenz werden nicht synchronisiert. Bewahren Sie eine unabhängige Sicherung auf.

## Familienplanung und Import

Werkzeuge verarbeiten eingegebene Daten lokal für Kaufplanung, Prognosen, Finanzanalyse, Abos, Schnellerfassung, Familienbudget und Schuldentilgung. Der Import liest ausgewählte kompatible OFX-, QFX-, CSV- und XLSX-Dateien mit möglichen Daten, Beträgen, Beschreibungen und Transaktionskennungen; vor dem Speichern erfolgt eine Prüfung, ohne Bankzugangsdaten. Das Familienbudget kann Namen oder Spitznamen, Einkommen, Beiträge, Ausgaben und Ziele speichern und eine verschlüsselte Nur-Lese-Zusammenfassung mit getrenntem Schlüssel teilen. Es ist kein Online-Familienkonto. Prüfen Sie den Inhalt und teilen Sie den Schlüssel getrennt; Empfänger können Kopien behalten, die nicht aus der Ferne widerrufen werden können. Schätzungen garantieren keine Ergebnisse.

## Windows: Daten und Lizenzen

Unter Windows nutzen strukturierte Datenbanken AES-256-GCM; der Schlüssel liegt im sicheren Windows-Speicher (Electron safeStorage/DPAPI), die optionale Zugangs-PIN hat 8–16 Ziffern. Audio ist nicht automatisch ebenso geschützt. Windows Hello wird nicht als verfügbar angeboten. Aufnahme, kompatible lokale Transkription und OCR hängen von Berechtigungen und Ressourcen ab; temporäre WAV-Dateien können nach Fehlern verbleiben. Win+H kann je nach Einstellung Online-Dienste nutzen. Unter Windows verwenden Sicherungen eine eigene 8- bis 16-stellige PIN und AES-256-GCM mit scrypt. Automatische Sicherungen erfordern eine laufende, entsperrte App. Erinnerungen können auf dem Sperrbildschirm erscheinen. Microsoft kann für Vertrieb und Updates Konto-, Geräte- und Installationsdaten verarbeiten. Die Windows-Version verwendet weder AdMob noch Ferntelemetrie des Entwicklers. Optionale Wechselkursabfragen senden Währungscodes, keine Salden. Daten bleiben bis zur Löschung; Exporte separat entfernen. Der Entwickler kann lokale Datenbanken nicht aus der Ferne löschen oder wiederherstellen.

## Optionale Diagnosen und Mitteilungen

In der offiziellen Android-Version sind Analytics, Crashlytics, Performance Monitoring und FCM-Mitteilungen freiwillig, unabhängig und standardmäßig deaktiviert. Lokale Diagnose übermittelt ihre Einträge nicht. Zugelassene Dienste können je nach Zweck Nutzungsereignisse, technische Kennungen, Geräte- und Verbindungsdaten, Fehler, Messwerte und Sprachthemen verarbeiten. Finanzbeträge, PIN, Notizen, Bilder und Audio werden nicht absichtlich hinzugefügt. Widerruf löscht bereits empfangene Daten nicht; technische SDK-Komponenten können weiterarbeiten. AdMob-Werbung und Kaufprüfung sind unten beschrieben.

## 1. App und Zweck

Diese Datenschutzerklärung gilt für Finanzielle Ruhe (vormals MyMoney, MeuDinheiro und MiDinero), entwickelt von Anselmo Eller, Android-Paket com.anspro.mymoney.app, Version 3.0.0. Die App hilft bei der Organisation von Ausgaben, Einnahmen, Notizen, Sprachaufnahmen, Aufgaben, Tagebuch und Sparzielen. Sie ist weder eine Bank noch ein Wertpapier- oder Zahlungsdienst.

Die wesentlichen persönlichen Einträge werden lokal gespeichert. Für deren Erstellung und Speicherung ist kein Online-Konto beim Entwickler erforderlich.

## 2. Eingegebene Informationen

Je nach Nutzung speichert die App Beträge, Zahlungstermine und -status, Einkommensquellen, Aufgaben und Erinnerungen, Notizen, Tagebucheinträge, Sparziele, Sprachaufnahmen, aus Fotos erkannten Text sowie Sprache, Land, Währung, Design und Zugriffseinstellungen.

Die optionale Zugangs-PIN besteht aus 8 bis 16 Ziffern. Eine eingerichtete PIN ist auch für geschützte Sicherungen und die Audioverwaltung nötig. Speichern Sie möglichst keine Bankpasswörter oder vollständigen Kartennummern in Notizen.

## 3. Lokale Speicherung und Sicherheit

Strukturierte Profildaten (einschließlich Finanzdaten, Einnahmen, Textnotizen und Aufgaben) werden lokal mit AES-256-GCM verschlüsselt. Die Schlüssel liegen im geschützten Speicher des Betriebssystems. Einzelne Anzeigeeinstellungen können anders geschützt sein.

Aufgenommene Audiodateien befinden sich im privaten App-Bereich, sind aber nicht automatisch wie die strukturierten Datenbanken verschlüsselt. PIN, Wiederherstellungscode und biometrische Authentifizierung nutzen Sicherheitsfunktionen des Geräts. Die App erhält oder speichert keine Fingerabdruckvorlagen.

Kein Schutz beseitigt alle Risiken, insbesondere auf manipulierten oder ungeschützten Geräten.

Unter „Lokale Diagnose und Nutzung“ in den Einstellungen speichert die App auf dem Gerät ungefähre Zählwerte für Starts, Funktionsaufrufe und lokale Vorgänge sowie eine begrenzte Liste technischer Fehlercodes. Zählwerte liegen in lokalen Einstellungen; die Fehlercodes im sicheren Systemspeicher. Es werden weder PINs, Geldbeträge, Notizinhalte, Profilkennungen, Fehlermeldungen noch Stacktraces erfasst. Es erfolgt keine Übermittlung an den Entwickler oder Analysedienste. Die Daten können separat gelöscht werden und messen keine Google-Play-Installationen.

## 4. Sprache, Transkription, Kamera und OCR

Mit Mikrofonberechtigung können Sprachnotizen lokal aufgenommen werden. Die Transkription bereits gespeicherter Dateien verlangt, sofern verfügbar, eine Spracherkennung auf dem Gerät und erlaubt keine Übertragung des Audios zur Verarbeitung im Netz. Dafür muss ein kompatibles lokales Sprachmodell vorhanden sein; einzelne Audioformate können dennoch nicht unterstützt werden. Live-Diktate sind getrennt und können je nach Gerät und Einstellungen Netzwerkdienste des Systems oder von Dritten verwenden.

Die Texterkennung (OCR) aus aufgenommenen oder ausgewählten Bildern erfolgt auf dem Gerät. Das Originalbild wird einer gespeicherten Notiz nicht automatisch beigefügt. Temporäre Dateien werden nach Möglichkeit entfernt; System und andere Apps können eigene Kopien behalten. Nur bestätigter Text wird als Notiz gespeichert.

Mehrere Notizen oder Audioeinträge können gelöscht werden. Bereits geteilte oder exportierte Kopien bleiben davon unberührt.

## 5. Sicherungen und Exporte

Alle Funktionen sind kostenlos, auch manuelle und automatische Sicherungen, unbegrenzte Wiederherstellungen und lokale Synchronisierung. Unter Android entfernt Pro nur die Werbung. Unter Windows sind alle Funktionen kostenlos, ohne Werbung oder Zusatzkauf. Portable v4-Sicherungen verwenden AES-256-GCM und scrypt; ein Zufallsschlüssel wird durch die bei Erstellung gültige PIN und den Wiederherstellungscode geschützt. Neue automatische Sicherungen verwenden diese Zugangsdaten und den ausgewählten lokalen Ordner; ältere Dateien benötigen ihre ursprünglichen Zugangsdaten. PIN-Änderungen ändern alte Dateien nicht. Automatische Sicherungen werden bei geöffneter oder fortgesetzter App versucht und sind bei geschlossener App nicht garantiert. .mymoney enthält kein Audio; .myaudio und .myaudiopack sind getrennte, entsprechend geschützte Exporte. Stellen Sie Daten vor Audioimport wieder her. PDF, TXT und direkt geteiltes Audio sind nicht automatisch PIN-geschützt. Speicherort und Löschung bestimmen Sie. Android-Systembackup bleibt deaktiviert. Backups übertragen keine Pro-Lizenz. Der Entwickler bietet kein Cloud-Backup.

## 6. Werbung und Datenschutzoptionen

In der kostenlosen Version kann Google AdMob Anzeigen ausliefern. Je nach Gerät, Einwilligung und Google-Richtlinien können Werbedienste IP-Adresse, Geräte- und Werbekennungen, Anzeigeninteraktionen und technische Diagnosedaten für Bereitstellung, Messung, Sicherheit und Betrugsabwehr verarbeiten.

Die App verwendet Googles User Messaging Platform (UMP), um in betroffenen Regionen Einwilligungen einzuholen und zu aktualisieren. Werbeanfragen erfolgen erst, wenn UMP sie zulässt. Bei Bedarf ist die Verwaltung der Werbepräferenzen in den Einstellungen verfügbar. Banner werden als nicht personalisiert angefragt; technische Daten können trotzdem verarbeitet werden. Die Ablehnung erforderlicher Werbeeinwilligungen hindert nicht an den persönlichen App-Funktionen.

Anerkannte Pro-Nutzer sehen keine Bannerwerbung. Altersbezogene und sonstige Anzeigenoptionen werden über das Google-SDK auf Android angewendet. Finanzdaten, Notizen und Audios werden von der App nicht an Werbenetzwerke gesendet.

### Firebase Analytics, Crashlytics und Performance Monitoring — freiwillig

Die offizielle Android-App Finanzielle Ruhe bietet drei getrennte Dienste von Google Firebase an: Analytics (Nutzungsstatistiken), Crashlytics (Fehlerdiagnose) und Performance Monitoring (Leistungsmessung). Jeder Dienst kann unter Einstellungen → Ihre Daten und Datenschutz → Berechtigungen und Einwilligungen einzeln zugelassen oder abgelehnt werden. Die Datenerfassung dieser drei Dienste ist standardmäßig deaktiviert und soll erst nach der jeweiligen Zustimmung aktiviert werden. Bei der ersten Nutzung oder nach einem Update kann ein Hinweis zur Prüfung erscheinen; das Öffnen des Menüs oder die Auswahl „Jetzt nicht“ ist keine Zustimmung. Diese Entscheidungen sind unabhängig von den AdMob-Werbeeinstellungen.

Bei Zustimmung zu Analytics kann Google Nutzungsereignisse wie Erststarts, Sitzungen und besuchte Bildschirme, App-Version, Gerätemodell und Betriebssystem, eine App-Instanzkennung und je nach SDK-Einstellungen Werbekennungen sowie einen aus der IP-Adresse abgeleiteten ungefähren Standort erhalten. Die Angaben helfen, die Nutzung zu verstehen und die App zu verbessern. Finanzbeträge, Kontobezeichnungen, Notiztexte und sonstige eingegebene Inhalte werden nicht absichtlich übermittelt.

Bei Zustimmung zu Crashlytics kann Google Absturzberichte, Meldungen nicht schwerwiegender Fehler, technische Stacktraces, Installationskennungen sowie Angaben zu App, System und Gerät erhalten, um Stabilitätsprobleme zu untersuchen. Benutzerdefinierte Diagnosen beschränken sich auf vordefinierte technische Codes. PINs, Kontostände, Notizen, Audio- oder Dokumentinhalte werden den Berichten nicht absichtlich hinzugefügt.

Bei Zustimmung zu Performance Monitoring kann Google Start-, Darstellungs- und Vorgangsdauern sowie Leistungs- und Netzwerkmetriken (etwa Anfragedauer und Dienst-URLs ohne URL-Parameter oder Anfrageinhalte) erhalten. Auch technische Gerätedaten, App-Version, Installationskennungen und ein ungefährer Standort können verarbeitet werden. Benutzerdefinierte Messungen verwenden feste technische Bezeichnungen und keine Finanz- oder persönlichen Inhalte.

Eine Ablehnung oder der Widerruf beeinträchtigt die Finanzfunktionen, Notizen, Aufgaben, lokalen Sicherungen und den Pro-Zugang nicht. Ein Widerruf beendet die künftige Erfassung durch den jeweiligen Dienst, löscht jedoch nicht automatisch bereits von Google empfangene Daten. Firebase-Infrastrukturkomponenten wie Firebase Installations können technische Installationskennungen für ihren Betrieb verwenden; deaktivierte Ereignisse verhindern daher nicht zwingend jede technische SDK-Verarbeitung. Google verarbeitet Daten gegebenenfalls nach eigenen Aufbewahrungs- und internationalen Übermittlungsregeln. Weitere Informationen bieten die Datenschutzrichtlinien von Google und Firebase; für vom Entwickler kontrollierte Daten gilt der Kontakt auf dieser Seite.

[Firebase: Privacy and Security](https://firebase.google.com/support/privacy) · [Google Privacy Policy](https://policies.google.com/privacy).

## 7. Pro-Käufe und Betrugsvermeidung

Google Play verarbeitet die Zahlung für das dauerhafte Pro-Produkt. Die App erhält keine vollständige Kartennummer. Zur Lizenzprüfung oder Wiederherstellung sendet sie per HTTPS Produktkennung, Google-Play-Kauftoken, zufällige Anfragekennung und einen temporären Play-Integrity-Token an einen Lizenzprüfserver in Google Cloud.

Der Server prüft Eigentum, Kaufstatus und Bestätigung über die Google Play Developer API. PIN, Finanzdaten, Notizen und Aufnahmen werden nicht übermittelt. Google Play, Play Integrity und Google Cloud können technische Sicherheitsinformationen, IP-Adressen und Zugriffsprotokolle nach ihren eigenen Betriebs-, Aufbewahrungs- und internationalen Übermittlungsregeln verarbeiten.

Eine Lizenz kann nach Gerätewechsel, Erstattung oder Wiederherstellung erneut geprüft werden. Play Integrity kann Käufe auf nicht zertifizierten oder unsicheren Geräten einschränken.

## 8. Benachrichtigungen und Berechtigungen

Mit Ihrer Zustimmung plant die App lokale Erinnerungen, die Titel und Termine von Rechnungen, Notizen oder Aufgaben in Systembenachrichtigungen anzeigen können. Je nach Geräteeinstellung können diese auch auf dem Sperrbildschirm sichtbar sein. Die Funktion kann in der App oder in Android deaktiviert werden. Die Zustellgenauigkeit hängt von Berechtigungen und Energiesparbeschränkungen ab.

Berechtigungen für Kamera, Mikrofon, Benachrichtigungen, Biometrie und Dateiauswahl werden erst bei Nutzung der jeweiligen Funktion angefragt. Bei automatischen Backups wird dauerhafter Zugriff nur auf den gewählten lokalen Ordner gewährt; er kann in Android oder durch Deaktivierung widerrufen werden.

Unter Berechtigungen und Einwilligungen werden Kamera, Mikrofon, Benachrichtigungen, exakte Alarme, Biometrie, Foto- und Dateiauswahl, Werbeoptionen sowie die drei Firebase-Dienste einzeln erläutert und verwaltet. Eine globale Option „Alle zulassen“ gibt es nicht. Soweit Android zuständig ist, zeigt die App den Systemdialog oder öffnet die Geräteeinstellungen; Datei- und Ordnerauswahl wird nur bei Bedarf angefordert. Ohne einzelne Berechtigungen können entsprechende Funktionen ausfallen; die grundlegenden Finanzfunktionen bleiben verfügbar.

## 9. Wechselkurse und externe Dienste

Eine optionale Startseitenanzeige ruft Referenz-Wechselkurse über die Frankfurter-API ab. Gesendet werden nur die dafür nötigen Währungscodes, nicht Kontostände, finanzielle Beträge oder Notizen. Der Anbieter kann technische Verbindungsdaten wie die IP-Adresse erhalten.

Freiwillig geöffnete Links (YouTube, Datenschutzerklärung, Store, Support) und Play-In-App-Updates unterliegen den Datenschutzrichtlinien der jeweiligen Anbieter. Wesentliche Dienste sind Google (Play, Billing, Play Integrity, AdMob/UMP, Google Cloud) sowie Frankfurter, abhängig von der Nutzung. Beachten Sie auch Googles Datenschutzerklärung.

[Google Privacy Policy](https://policies.google.com/privacy?hl=de)

## 10. Aufbewahrung und Löschung

Lokale Einträge bleiben bis Löschung, Datenbereinigung oder Deinstallation erhalten. Kategorien und Profile lassen sich in Einstellungen löschen; Exporte und empfangene Kopien auf anderen Geräten getrennt entfernen. Der Entwickler betreibt kein Online-Konto und keinen zentralen Sync-Server und kann lokale Datenbanken nicht aus der Ferne lesen, wiederherstellen oder löschen. Externe technische Aufbewahrung hängt von Anbieter und rechtlichen Pflichten ab. Nutzen Sie den Datenschutzkontakt für geltende Rechte auf Auskunft, Berichtigung, Löschung usw. (u.a. DSGVO und LGPD). Senden Sie keine PIN oder Finanzdaten an den Support. Die offiziellen Websites werden auf GitHub Pages gehostet, das technische Zugriffsdaten wie IP-Adressen verarbeiten kann. Externe Videos und Links, etwa YouTube und Stores, unterliegen den Richtlinien der Anbieter.

## 11. Kinder und Jugendliche

Die App richtet sich nicht speziell an Kinder. Es gilt die bei Google Play angegebene Altersfreigabe, gegebenenfalls mit Aufsicht einer erziehungsberechtigten Person. Die App bietet keine regulierten Finanzdienstleistungen.

## 12. Ihre Rechte, Änderungen und Kontakt

Sie können lokale Einträge in der App einsehen, korrigieren und löschen. Soweit anwendbare Gesetze, darunter die brasilianische LGPD sowie die europäische/britische DSGVO, dies vorsehen, können Sie Rechte bezüglich personenbezogener Daten geltend machen, die gegebenenfalls vom Entwickler verarbeitet werden. Werbeentscheidungen lassen sich über die entsprechenden App- und Anbieterfunktionen verwalten. Der Support kann Ihre verschlüsselten lokalen Daten ohne Gerätezugriff nicht wiederherstellen.

Bei Änderungen von Funktionen, Dienstleistern oder rechtlichen Pflichten kann diese Erklärung aktualisiert werden. Das oben angegebene Datum kennzeichnet die aktuelle Fassung.

## 13. Verantwortlicher und Kontakt

Entwickler und Datenschutzkontakt: Anselmo Eller — moneyproapp@gmail.com.

[moneyproapp@gmail.com](mailto:moneyproapp@gmail.com)

## Optionale offizielle Mitteilungen — Firebase Cloud Messaging

In kompatiblen Android-Versionen kann Finanzielle Ruhe allgemeine Hinweise zu Updates, Wartung und Neuerungen über Google Firebase Cloud Messaging (FCM) senden. Die Funktion ist standardmäßig deaktiviert und wird erst nach Ihrer ausdrücklichen Zustimmung in der Benachrichtigungszentrale und der erforderlichen Android-Berechtigung eingeschaltet.

Mit Ihrer Zustimmung kann Firebase ein technisches Registrierungstoken und Installationskennungen, das Thema der gewählten App-Sprache, IP-Adresse sowie technische Geräte- und Zustelldaten verarbeiten. Diese Angaben dienen der Zustellung. Finanzbeträge, Ausgaben, PIN, Notizinhalte, Aufnahmen oder Sicherungsdateien werden nicht in FCM-Nachrichten übertragen. Der Entwickler betreibt keine eigene Nutzertoken-Datenbank.

Die Nachrichtensprache richtet sich nach der App-Einstellung, nicht zwingend nach der Android-Sprache. Beim Sprachwechsel versucht die App, das alte Thema zuerst abzumelden und anschließend das neue zu abonnieren. Ohne Internet können Änderungen und Abmeldungen bis zur nächsten Verbindung ausstehen. Eine Zustellung ist nicht garantiert; Benachrichtigungen können je nach Geräteeinstellung auf dem Sperrbildschirm erscheinen.

Sie können diese Mitteilungen jederzeit in der Benachrichtigungszentrale deaktivieren. Die Option ist unabhängig von lokalen Erinnerungen, Analytics, Crashlytics, Performance Monitoring und Werbeeinstellungen. Google verarbeitet technische Daten gemäß seinen Datenschutzregeln. Ein Pro-Kauf ist nicht erforderlich.

[Firebase Privacy and Security](https://firebase.google.com/support/privacy) · [Google Privacy Policy](https://policies.google.com/privacy)

## 14. Rechtsgrundlagen und Betroffenenrechte

Die lokale Verarbeitung dient den von Ihnen gewünschten Funktionen. Soweit einschlägig, stützen sich Kaufprüfung und Betrugsabwehr auf die Dienstleistung und berechtigte Sicherheitsinteressen. Bei einwilligungspflichtiger Werbung gelten Ihre Entscheidung und regionale Rechtsvorschriften. Rechtliche Pflichten können weitere technische Daten erfordern.

Nach anwendbarem Recht, insbesondere DSGVO und gegebenenfalls brasilianischer LGPD, können Sie Auskunft, Berichtigung, Löschung, Datenübertragbarkeit, Widerspruch oder Widerruf einer Einwilligung verlangen. Für vom Entwickler kontrollierte Daten schreiben Sie an moneyproapp@gmail.com. Rein lokale Daten verwalten Sie in der App; bei Drittdaten wenden Sie sich auch an deren Anbieter.

[Datenschutzerklärung](https://anselmoeller.github.io/mymoney-privacidade/de/) · [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement)

## Paz Financeira in den offiziellen Stores herunterladen

- [Android — Google Play](https://play.google.com/store/apps/details?id=com.anspro.mymoney.app)
- [Windows — Microsoft Store](https://apps.microsoft.com/detail/9N6FN4RZTFW4)

## 3.0.0 · Datenschutzerklärung

Referenzversion 3.0.0. Prüfen Sie die verfügbare Version im jeweiligen Store.

Unter Android nutzt das Live-Notizdiktat den Sprachdienst des Systems, der je nach Anbieter und Einstellungen Sprache online verarbeiten kann. In Version 3.0.0 bevorzugt die Schnellerfassung lokale Erkennung; ist sie nicht verfügbar, kann nach einem Hinweis auf mögliche Online-Verarbeitung ausdrücklich der Systemdienst gewählt werden. Die Transkription kompatibler Aufnahmedateien bleibt lokal. Unter Windows nutzt die integrierte Erkennung eine kompatible lokale Engine. Die Verfügbarkeit hängt von Mikrofon, Berechtigungen, Sprache und installierten Modellen ab. Audioübertragung im lokalen Netz ist getrennt und optional, nur bei Aktivierung. Kompatible Sicherungen können Einstellungen und Erkundungsfortschritt enthalten, jedoch keine PIN, Lizenz oder Sync-Zugangsdaten.
