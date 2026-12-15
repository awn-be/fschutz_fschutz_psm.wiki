# App
* Beim Laden der App prüft der Workflow "wf_fschutz_psm_loadlayer" ob der User ein Kontroller oder Erfasser ist und ob die DE- oder FR-App geöffnet wurde. Wenn Kontroller, dann lädt es die Ebene "Einzelanwendung (alle)" und die Tabelle "Spritzmittelmischung" hinein. Der Workflow ist bei der Karteninitialisierung (Ereignis>Karten initialisiert) hinterlegt
* Die App beinhaltet zwei spezifische Tools (Spritzmittelrechner, Abschluss)

<img width="240" height="117" alt="image" src="https://github.com/user-attachments/assets/6e4aebd6-1d62-4c33-a8a9-edf1100cec15" />

Mit dem Tool "Abschluss" werden alle offenen Einzelanwendungen auf einmal abgeschlossen

# Dienste
Es werden hauptsächlich mit gehosteten Diensten gearbeitet. Der Grund ist, dass diese auch in Field Maps für die Offline-Erfassung genutzt werden können.
## fschutz_psm_editieren
(Editortracking aktiv, jeder sieht nur seine eigenen Features)
* **Einzelanwendung/Application individuelle:** -> Def.Query auf Status "in Bearbeitung"
* **Einzelanwendung (field maps)/Application individuelle (field maps):** -> keine Def-Query, jedoch werden nur die "In Bearbeitung" dargestellt. Grund: Diese Ebene wird in Field Maps verwendet und dort wird kein Def-Query unterstützt
* **Einzelanwendung (alle)/Application individuelle (tous):** -> diese Ebenen werden für den View "_fschutz_psm_einzelanwendung_mischung_alle_de/fr_view_" verwendet. Sie werden bei den Kontrollern beim Öffnen der App hineingeladen
* **Spritzmittelmischung/Mélange de produits phytosanitaires**

## Fschutz_psm_editgrundl
(Editortraking inaktiv)
* **Spritzmittelprodukt:** -> Tabelle wird im Hintergrund für den Spritzmittelrechner verwendet, um Konzentrat, etc. abzufüllen

## Fschutz_psm_grundl_de/fr
* **Anwendung verboten:** -> zeigt, wo Spritzmitteleinsatz nicht erlaubt ist. Daten werden mittels FME-Workbench berechnet.

# Hosted-Views
## fschutz_psm_abgeschlossen_de
(Editortracking aktiv, jeder sieht nur seine eigenen Punkte)
* Wurde von Einzelanwendung (field maps) abgeleitet (fschutz_psm_editieren), weil dort kein Def-Query definiert ist. Innerhalb View wird aber ein Def-Query auf die abgeschlossenen erstellt (anwendstatus = 2)
## fschutz_psm_einzelanwendung_mischung_alle_de/fr_view
(Editortracking inaktiv, keine Def-Query)

-> Wenn ein Kontroller die App öffnet, werden diese Ebenen geladen. Da keine Def-Query können die Kontroller alle Daten sehen

# Funktionen
* Plättlinr wird automatisch berechnet (letzte Nr. + 1)
* Spritzmittelprodukt wird automatisch vorgeschlagen (letztes verwendetes Mittel)

# Spezialitäten
* Da die Dienste ghostet sind, liegen die Daten nicht auf der DB. Somit gibt es keine Triggers. Die Daten zu Revier, Gemeinde, WA, etc. werden im Workflow erhoben (Change-Event Geometrie)

# Berechtigungen
* Nur User, welche in der Gruppe "AWN_PSM_Erfasser" sind, haben Zugriff auf die App und Dienste
* User, welche zusätzlich in der Gruppe "AWN_Kontroller" sind, haben Kontrollreche -> sehen alle Punkte (entsprechender View wird beim Öffnen der App geladen). Ansonsten gibt es keine Unterschiede zum Erfasser.

# Field Maps
* Angaben zu Revier, Gemeinde, Waldabteilung und Koordinaten werden erfasst. Hingegen "create_group" wird nicht erfasst, wenn der User offline arbeitet.



# FME
* Die **Verbotszonen** wurden mit folgendem Workbench aufbereitet: "K:\GIS_THEMEN\FSCHUTZ\PSM\2027\fme\fschutz_psm_grundl.fmw"
* Täglich wird ein **Backup** erstellt. Dazu ist folgender Workbench auf dem FME-Server publiziert: "fschutz_psm_backup"