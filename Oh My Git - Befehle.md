Hier ist eine ausführliche Liste der Git-Befehle, die im "Oh My Git" Lernspiel vorkommen, inklusive Beispielen und Erklärungen.

\#\#\# Git-Befehle mit Beispielen und Erklärungen

\*\*\*

\*\*git init\*\*    
Erstellt ein neues, leeres Git-Repository im aktuellen Verzeichnis.    
Beispiel:    
\`\`\`bash  
git init  
\`\`\`  
Erklärung: Damit beginnt die Versionsverwaltung in einem Projektordner.

\*\*\*

\*\*git clone \<URL\>\*\*    
Kopiert ein bestehendes Remote-Repository lokal auf den Rechner.    
Beispiel:    
\`\`\`bash  
git clone https://github.com/benutzer/repo.git  
\`\`\`  
Erklärung: Nutze diesen Befehl, um eine vorhandene Codebasis zu holen.

\*\*\*

\*\*git status\*\*    
Zeigt den Status der Arbeitskopie und welche Dateien geändert oder zum Commit bereit sind.    
Beispiel:    
\`\`\`bash  
git status  
\`\`\`  
Erklärung: Hilft zu sehen, welche Dateien geändert, hinzugefügt oder gestaged sind.

\*\*\*

\*\*git add \<Datei\>\*\* oder \*\*git add .\*\*    
Fügt Änderungen zum Staging-Bereich hinzu (bereit zum Commit).    
Beispiel:    
\`\`\`bash  
git add index.php  
\`\`\`  
oder    
\`\`\`bash  
git add .  
\`\`\`  
Erklärung: Vorbereitung der Dateien, um gesichert zu werden.

\*\*\*

\*\*git commit \-m "Nachricht"\*\*    
Erstellt einen neuen Commit mit einer erklärenden Nachricht.    
Beispiel:    
\`\`\`bash  
git commit \-m "Feature Login implementiert"  
\`\`\`  
Erklärung: Speichert den aktuellen Stand der gestagten Änderungen dauerhaft.

\*\*\*

\*\*git log\*\*    
Zeigt die Historie aller Commits im aktuellen Branch.    
Beispiel:    
\`\`\`bash  
git log  
\`\`\`  
Erklärung: Ermöglicht Nachverfolgung von Änderungen und wem sie zugeordnet sind.

\*\*\*

\*\*git branch\*\*    
Listet alle lokalen Branches auf oder erstellt einen neuen.    
Beispiel:    
\`\`\`bash  
git branch  
git branch feature/login  
\`\`\`  
Erklärung: Branches ermöglichen parallele Entwicklungszweige.

\*\*\*

\*\*git checkout \<Branch\>\*\*    
Wechselt zu einem anderen Branch.    
Beispiel:    
\`\`\`bash  
git checkout main  
\`\`\`  
Erklärung: Man arbeitet immer in einem Branch, hier schaltest du um.

\*\*\*

\*\*git checkout \-b \<neuer Branch\>\*\*    
Erstellt einen neuen Branch und wechselt direkt zu ihm.    
Beispiel:    
\`\`\`bash  
git checkout \-b feature/header  
\`\`\`  
Erklärung: Praktisch, um neue Features isoliert zu entwickeln.

\*\*\*

\*\*git merge \<Branch\>\*\*    
Fügt Änderungen von einem Branch in den aktuellen Branch ein.    
Beispiel:    
\`\`\`bash  
git merge feature/login  
\`\`\`  
Erklärung: Zusammenführung von Entwicklungen.

\*\*\*

\*\*git pull\*\*    
Holt Änderungen vom Remote-Repository und merged sie mit dem lokalen Branch.    
Beispiel:    
\`\`\`bash  
git pull origin main  
\`\`\`  
Erklärung: Synchronisation mit dem Remote-Repository.

\*\*\*

\*\*git push\*\*    
Überträgt lokale Commits ins Remote-Repository.    
Beispiel:    
\`\`\`bash  
git push origin feature/login  
\`\`\`  
Erklärung: Code an das zentrale Repository senden.

\*\*\*

\*\*git reset \--hard \<Commit\>\*\*    
Setzt das Arbeitsverzeichnis und den Staging-Bereich auf den Zustand eines bestimmten Commits zurück. Vorsichtig verwenden\!    
Beispiel:    
\`\`\`bash  
git reset \--hard HEAD\~1  
\`\`\`  
Erklärung: Rückgängig machen von Änderungen.

\*\*\*

\*\*git revert \<Commit\>\*\*    
Erzeugt einen neuen Commit, der einen vorherigen rückgängig macht, ohne die Historie zu ändern.    
Beispiel:    
\`\`\`bash  
git revert ab12cd34  
\`\`\`  
Erklärung: Sicherheitsmäßig Änderungen rückgängig machen.

\*\*\*

\*\*git rm \<Datei\>\*\*    
Entfernt eine Datei aus dem Arbeitsverzeichnis und bereitet die Löschung vor.    
Beispiel:    
\`\`\`bash  
git rm test.txt  
\`\`\`  
Erklärung: Entfernt Dateien aus der Versionskontrolle.

\*\*\*

\*\*git fetch\*\*    
Holt die neuesten Änderungen vom Remote-Repository, updated aber nicht den lokalen Arbeitszweig.    
Beispiel:    
\`\`\`bash  
git fetch origin  
\`\`\`  
Erklärung: Kontrolle über wann man die Änderungen integriert.

\*\*\*

\*\*git rebase \<Branch\>\*\*    
Nimmt die Änderungen eines Branches und basiert sie auf einem anderen Branch neu (dient der sauberen Historie).    
Beispiel:    
\`\`\`bash  
git rebase main  
\`\`\`  
Erklärung: Organisieren der Commit-Historie.

\*\*\*

