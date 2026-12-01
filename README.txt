APK mit GitHub bauen
1. Auf github.com anmelden, oben rechts "+" > "New repository", Namen eingeben (z. B. arbeitsnachweis), "Create repository".
2. "uploading an existing file" anklicken. Den INHALT dieses entpackten Ordners hineinziehen (nicht die ZIP-Datei). Unten "Commit changes".
3. Oben auf "Actions" klicken. Der Lauf "APK bauen" startet von selbst und dauert ca. 3-5 Minuten.
   Falls kein Lauf erscheint: Der versteckte Ordner ".github" wurde nicht hochgeladen.
   Dann "Add file" > "Create new file", als Namen  .github/workflows/build.yml  eingeben,
   den Inhalt aus WORKFLOW-build.yml einfügen und speichern.
4. Ist der Lauf grün, öffne ihn und lade unter "Artifacts" die Datei "Arbeitsnachweis-APK" herunter (ZIP, darin app-debug.apk).
5. Die APK aufs Handy bringen und antippen. Android fragt einmal, ob Installationen aus dieser Quelle erlaubt sind: erlauben.
