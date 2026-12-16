Mehr Platz & mehr Sicherheit
----------

Storage & Backup Lösungen
==========

Für deinen Server gibt es bei netcup vier Erweiterungen rund um Speicher und Datensicherung. Jede löst ein anderes Problem. Hier findest du heraus, welche du brauchst.

**Vier Optionen, unterschiedliche Use-Cases**
----------

Zusätzlicher Speicher schützt deine Daten nicht automatisch, und ein Snapshot ersetzt kein Backup, weil er auf demselben System liegt wie dein Server. Die vier einzelnen Lösungen sind deshalb keine Alternativen, sondern ergänzen sich gegenseitig. Wichtig ist der Unterschied zwischen Speicherplatz und Sicherung: Viele nutzen eine Kombination, etwa Backup für die tägliche Sicherung und Snapshots vor größeren Änderungen.

Die folgende Übersicht zeigt dir, was jede Lösung bei netcup kann, wofür sie gedacht ist und wo ihre Grenzen liegen.

### Entscheidung in drei Fragen ###

* #### Geht es dir um Sicherheit oder um reinen Platz?  ####

* #### Soll alles automatisch laufen oder steuerst du selbst?  ####

* #### Greift ein Server auf die Daten zu oder mehrere? ####

* [](https://www.netcup.com/de/storage-und-backup-loesungen/snapshots)

  ###  ###

  Snapshots
  ----------

  #### Du willst Änderungen machen und bei Bedarf schnell zurück ####

  Bevor du ein Update einspielst oder etwas umbaust, hältst du den aktuellen Stand deiner Disk fest. Läuft etwas schief, setzt du sie mit wenigen Klicks zurück. Snapshots liegen auf demselben System wie dein Server. Offline-Snapshots kannst du gegen Gebühr exportieren, herunterladen oder auf einen anderen deiner Server übertragen.

  [Mehr erfahren](https://www.netcup.com/de/storage-und-backup-loesungen/snapshots)

* [](https://www.netcup.com/de/storage-und-backup-loesungen/automatisches-backup)

  ###  ###

  Automatische Backups
  ----------

  #### Du willst deine Daten absichern, ohne dich darum zu kümmern ####

  Einmal aktiviert, sichern wir deine Disk jeden Tag automatisch auf einem separaten physischen System. Die letzten 7 Backups stehen dir zur Verfügung, und die Wiederherstellung startest du selbst im Server Control Panel. Du musst nichts selbst einrichten oder planen. Du buchst das Backup pro Disk und kannst es jederzeit kündigen. Gegen Gebühr lassen sich Backups auch exportieren und herunterladen.

  [Mehr erfahren](https://www.netcup.com/de/storage-und-backup-loesungen/automatisches-backup)

* [](https://www.netcup.com/de/storage-und-backup-loesungen/local-block-storage)

  ###  ###

  Local Block Storage
  ----------

  #### Dir geht der Speicherplatz aus und du brauchst mehr ####

  Du erweiterst deinen Server um zusätzliche Disks, ab 1 GB und ohne Mindestlaufzeit mit monatlicher Abrechnung. So wächst dein Server mit deinen Daten mit. Local Block Storage ist reiner Speicherplatz, keine automatische Sicherung und liegt auf demselben System wie dein Server.

  [Mehr erfahren](https://www.netcup.com/de/storage-und-backup-loesungen/local-block-storage)

* [](https://www.netcup.com/de/storage-und-backup-loesungen/storage-space)

  ###  ###

  Storage Space
  ----------

  #### Speicher für mehrere Server oder deine eigene Backup-Lösung ####

  Storage Space ist dein Netzwerkspeicher auf einem redundanten Speichersystem außerhalb deines Servers. Du bindest ihn per NFS ein, nutzt ihn von mehreren Servern und externen Clients aus und bestimmst selbst, was, wann und wie lange du speicherst. Das ist ideal für Admins mit eigener Backup-Strategie.

  [Mehr erfahren](https://www.netcup.com/de/storage-und-backup-loesungen/storage-space)

Typische Use Cases & Kombinationen
----------

Schon einzeln sind Snapshots, automatische Backups, LBS und Storage Space wichtige Tools, mit denen man seine Daten auf die eine oder andere Weise schützen kann. Doch erst in Kombination miteinander entfalten sie ihr volles Potenzial. Die hier genannten Use Cases sind nur der Anfang und können auf verschiedenste Weise erweitert und neu gedacht werden.

* ### Website oder Shop auf einem Server ###

  Das Backup sichert täglich deine Disk, vor Updates setzt du zusätzlich einen Snapshot für den schnellen Rückweg.

* ### Wachsende Datenbank ###

  Mit Local Block Storage bekommt deine Datenbank mehr Platz, mit dem Backup für Local Block Storage sicherst du auch diese Disk täglich.

* ### Server mit geteilten Daten ###

  Uploads, Medien oder Konfigurationen liegen zentral auf Storage Space, die Systemdisks deiner Server sicherst du mit dem Backup.

* ### Eigene Backup-Strategie  ###

  Das Backup sorgt für eine schnelle Wiederherstellung bei netcup. Eine weitere Kopie legst du mit deinen eigenen Tools auf Storage Space ab oder lädst einen Backup-Export zu dir herunter.

Dein Server, deine Daten, deine Entscheidung
----------

Bei Root-Servern und VPS hast du die volle Kontrolle. Das heißt auch, dass du entscheidest, wie deine Daten gesichert werden. Wir stellen dir die Werkzeuge bereit: vom automatischen Backup, das ohne Aufwand täglich läuft, bis zum Netzwerkspeicher für deine eigene Strategie. Überleg dir am besten schon heute deine Strategie. Dann kannst du dich entspannt zurücklehnen.

Backup

Snapshot

Local Block Storage

Storage Space

Use Case

Automatische Datensicherung

Rückweg von Änderungen

Mehr Speicher für einen Server

Gemeinsamer Netzwerkspeicher

Aufbewahrungsdauer

automatisch, täglich

manuell im SCP

Selbstverwaltung

Selbstverwaltung

Speicherort

externes Speichersystem

 Es handelt sich hierbei um kein Offsite Backup. Garantiert ist ein anderer physischer Node, der sich am selben Standort befinden kann.

selbes Server-System

selbes Server-System

externes Speichersystem

Schutz bei Hardwareausfall

enthalten

nicht enthalten

nicht enthalten

enthalten

Nutzbar von mehreren Servern

nicht enthalten

nicht enthalten

nicht enthalten

enthalten

Einrichtung notwendig

nein

nein

Disk partitionieren, formatieren

NFS einbinden, IP-Freigabe

Export möglich

enthalten

enthalten

direkter Zugriff auf Disk

direkter Zugriff auf Disk

Bestellung

CCP, Neubestellung im Shop

CCP

CCP

CCP

Verfügbar für

alle Root-Server und VPS

alle Root-Server und VPS

ausgewählte RS und VPS

 Root-Server ab G9, VPS x86 ab G10, VPS ARM64 G11, vGPU, ausgewählte G11s- und Lite-Tarife

alle Root-Server und VPS

Laufzeit & Kündigung

keine Mindestlaufzeit

 Abrechnung bis zum Kündigungstag

nicht enthalten

keine Mindestlaufzeit

 Abrechnung bis zum Kündigungstag

keine Mindestlaufzeit

 Ein Storage Space ist Add-on eines vServers. Wenn also der vServer gekündigt wird, wird auch der Storage Space gelöscht.

Abrechnung

fester Monatspreis je Disk

ab 1,00 € / Snapshot

 Preis variiert je nachdem, wie viele Snapshots man auf einmal bestellt. Start bei 1,00 € / Snapshot.

0,012 € / GB

 pro GB tagesbasiert

Fixer Tarifpreis
\+ ab 0,024 € / GB mehr

 ab 0,024 € pro GB

[zu Backups](https://www.netcup.com/de/storage-und-backup-loesungen/automatisches-backup)

[zu Snapshots](https://www.netcup.com/de/storage-und-backup-loesungen/snapshots)

[zu Local Block Storage](https://www.netcup.com/de/storage-und-backup-loesungen/local-block-storage)

[zu Storage Space](https://www.netcup.com/de/storage-und-backup-loesungen/storage-space)

FAQs zu Storage und Backup Lösungen
----------

* #### Was passiert mit meinen Snapshots, wenn ich ein Backup zurückspiele? ####

  Die Ziel-Disk wird vollständig überschrieben, vorhandene Snapshots dieser Disk werden dabei gelöscht. Willst du den aktuellen Stand behalten, spiel das Backup auf eine andere Disk oder einen Server zurück.

* #### Kann ich die Lösungen kombinieren? ####

  Ja, sie ergänzen sich. Ein typisches Setup: LBS für mehr Platz, das Backup für die tägliche Sicherung und ein Snapshot vor jedem größeren Update.

* #### Wann passt Storage Space besser als das Backup? ####

  Das Backup passt, wenn du nichts einrichten willst: aktivieren, fertig.

  Storage Space passt, wenn du eine eigene Backup-Strategie hast und selbst bestimmst, was, wann und wie lange du speicherst, zum Beispiel mit restic, borg oder rsync. Außerdem ist er die Wahl, wenn mehrere Server oder externe Clients auf denselben Speicher zugreifen sollen.

* #### Wie werden die Lösungen abgerechnet? ####

  Backup: fester Monatspreis je Disk, keine Abrechnung nach Verbrauch. Jederzeit kündbar, abgerechnet wird anteilig. Local Block Storage: 0,012 € pro GB und Monat zzgl. MwSt., tagesgenau abgerechnet und ohne Mindestlaufzeit. Storage Space: Grundvolumen ab 250 GB inklusive, weiterer Speicher nach Verbrauch ab 0,024 € pro GB. Speicher und Traffic sind im Tarif inklusive. Snapshots: Verfügbar ab 1,00 € pro Snapshot im CCP.

* #### Reicht ein Snapshot als Datensicherung? ####

  Nein. Fällt die Hardware aus, ist auch der Snapshot weg. Für echte Sicherheit brauchst du Daten auf einem getrennten System, also ein Backup oder Storage Space.

* #### Brauche ich für Local Block Storage ein eigenes Backup? ####

  Ja. Local Block Storage ist keine Backup-Lösung. Backups für Local Block Storage buchst du separat im CCP.

* #### Kann ich meine Daten herunterladen oder mitnehmen? ####

  Ja. Backups und Offline-Snapshots lassen sich gegen Gebühr exportieren und herunterladen. Offline-Snapshots kannst du außerdem auf einen anderen deiner Server übertragen. Auf Storage Space greifst du per NFS zu, auch von externen Clients. Ein Export liegt 48 Stunden lang zum Download bereit und kostet ab 1,00 € pro Export.

* #### Ist Local Block Storage eine Datensicherung? ####

  Nein. Local Block Storage (LBS) ist zusätzlicher Speicherplatz für deinen Server, ab 1 GB und je nach Produkt bis 8 TB. Für die Absicherung deiner Daten gibt es das Backup.

* #### Wo finde ich weitere Infos? ####

  Weitere Informationen sowie die Dokumentation findest du im [Help Center](https://www.netcup.com/de/helpcenter).

### Weitere Angebote ###

[Root-Server](https://www.netcup.com/de/server/root-server)

[Automatisches Backup](https://www.netcup.com/de/storage-und-backup-loesungen/automatisches-backup)

[Details zu unseren vServern](https://www.netcup.com/de/server/vserver-guenstig-qualitaet)

[VPS (x86)](https://www.netcup.com/de/server/vps)

[Snapshots](https://www.netcup.com/de/storage-und-backup-loesungen/snapshots)

[CD-ROMs / DVDs / Images](https://www.netcup.com/de/server/vserver-images)

[VPS (ARM64)](https://www.netcup.com/de/server/arm-server)

[Local Block Storage](https://www.netcup.com/de/storage-und-backup-loesungen/local-block-storage)

[Reseller-Angebote](https://www.netcup.com/de/vserver-reseller)

[vServer Lite](https://www.netcup.com/de/server/vps-lite)

[Storage Space](https://www.netcup.com/de/storage-und-backup-loesungen/storage-space)

[Erweiterungen](https://www.netcup.com/de/server/kvm-server-erweiterungen)
