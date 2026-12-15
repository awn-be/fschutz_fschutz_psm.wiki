**App:**
* Beim Laden der App prüft der Workflow "wf_fschutz_psm_loadlayer" ob der User ein Kontroller oder Erfasser ist und ob die DE- oder FR-App geöffnet wurde. Wenn Kontroller, dann lädt es die Ebene "Einzelanwendung (alle)" und die Tabelle "Spritzmittelmischung" hinein. Der Workflow ist bei der Karteninitialisierung (Ereignis>Karten initialisiert) hinterlegt
* Die App beinhaltet zwei spezifische Tools (Spritzmittelrechner, Abschluss)
