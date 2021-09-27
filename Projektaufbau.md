# DataLibrary
Unter Abhängigkeiten sind alle relevanten NuGet-Packages.
DataLibrary wird im Hauptprogramm unter den Abhängigkeiten angegeben (_Projektverweis hinzufügen..._)

Im Ordner _"Models"_ sind vorrübergehende Models um Listen oder Enumerables aufzubauen.

**VERALTET?**
Die Klasse, sowie das Interface _SqlDataAccess_ und _ISqlDataAccess_ ermöglichen das Anzeigen (LoadData) und das Speichern/Löschen/Hinzufügen (SaveData). Somit braucht man nur eine Zeile Code.


Die Klasse, sowie das Interface _UserData_ und _IUserData_ sind für die Abfragen vorhanden.
Sollte sich der INSERT String ändern, ist er in der _UserData.cs_ anzupassen.


# Hauptapp
Unter Abhängigkeiten ist nur die DataLibrary eingebunden.
Unter Models sind die Hauptdatenbank-Models