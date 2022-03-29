# Schreiben
1. Einen "Issue" für die Aufgabe erstellen (sofern dieser noch nicht existiert)
1. Verschiebe den Issue auf "In Arbeit"
1. Trage dich in den Issue als "Assignee" ein
1. Erstelle einen Branch für den Issue (wenn man den Issue betrachtet geht dies in der Seitenleiste rechts unter "Create a branch")
1. Wechsele in deiner lokalen Umgebung auf diesen Branch, indem du `git checkout <branch_name>` ausführst
1. Bearbeite den Issue
1. Wenn du fertig bist schiebe den Issue auf "Review"
1. Erstelle eine "Merge Request" für den Branch
1. Warte, dass jemand die Merge Request approved
1. Merge die Merge Request

# Reviewen
1. Trage dich als "Reviewer" in den Issue ein
1. Betrachte die "Files Changed" und überprüfe, ob alle Änderungen sinnvoll sind und nichts kaputt machen
1. Lasse die Änderungen lokal laufen und prüfe, ob alles funktioniert
1. Merke Probleme als Kommentare in der "Files Changed" Ansicht an
1. Beende die Review. Wenn Änderungen gemacht werden müssen klicke auf "Request Changes" und sonst auf "Approve"
1. Der ursprüngliche Autor und **nicht** der Reviewer merged den Branch