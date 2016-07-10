Wir haben 2 Hauptbranches - `master` und `develop`. 

Im `master` Branch sollte sich immer eine gültige Release Version befinden, die jederzeit für die Produktivumgebung verwendet werden kann. 

Im `develop` Branch befinden sich alle Änderungen, die nach der neuesten Release Version stattgefunden haben, die also für die nächste Version geplant sind.

Für jedes Feature ist ein neuer Branch vom Branch `develop` abzuzweigen und später, sofern das Feature vollständig implementiert wurde, über einen Merge Request in `develop` zurück zu mergen (via Merge Request).