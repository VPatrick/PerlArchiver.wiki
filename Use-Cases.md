## Diagramm
![Use-Case-Diagramm](./perlarchiver_use_case.png)

Das Diagramm kann in http://draw.io/ als XML-Datei importiert und bearbeitet werden.

## Use-Case-Spezifikation

|     Use Case          | Create |
|:--------------------- |:------ |
| **Aktor**             | Anwender |
| **Ziel**              | Es soll ein Archiv von einem Verzeichnis mit den Unterverzeichnissen erstellt werden. |
| **Vorbedingungen**    |Das Verzeichnis, von dem das Archiv erstellt werden soll muss vorhanden sein. Das Verzeichnis, in dem das Archiv erstllt werden soll muss vorhanden sein. |
| **Interaktionsfolge** |Verzeichnis erstellen und Dateien kopieren. Wenn schon ein Archiv vorhanden ist, dann Verzeichnis erstellen, Dateien kopieren und die vom alten Verzeichnis aus auf die Dateien des neuen Verzeichnisses verlinken.
| **Regeln**             | Das Zielverzeichnis muss vorhanden sein. Das Zielverzeichnis darf kein Unterverzeichnis vom Quellverzeichnis sein. |
| **Nachbedingungen**   |Ein Archiv wurde, gemäß den Regeln, erstellt. |

|      Use Case         | Restore |
|:--------------------- |:------- |
| **Aktor**             | Anwender |
| **Ziel**              | Es wird aus einem Archiv der komplette Verzeichnisbaum wiederhergestellt. |
| **Vorbedingungen**    | Das wiederherzustellende Archiv muss vorhanden sein. |
| **Interaktionsfolge** | Suchen des letzten gültigen Archivs vom angegebenen Zeitpunkt. Prüfen ob Zielverzeichnis vorhanden ist. Wenn Zielverzeichnis vorhanden ist, dann Archiv, Verzeichnis oder Datei kopieren. |
| **Regel**             | Wenn Archiv, Verzeichnis oder Datei vorhanden ist, dann Aktionen ausführen. |
| **Nachbedingungen**   | Das Archiv wurde wiederhergestellt. |

|       Use Case        | Delete |
|:--------------------- |:------ |
| **Aktor**             | Anwender |
| **Ziel**              | Es soll ein bestimmtes Archiv oder Unterverzeichnis oder eine einzelne Datei gelöscht werden. |
| **Vorbedingungen**    | Das zu löschende Objekt (Archiv, Verzeichnis, Datei) muss vorhanden sein. |
| **Interaktionsfolge** | Prüfen, ob Archiv, Verzeichnis oder Datei vorhanden ist. Wenn vorhanden, dann nachfragen, ob gelöscht werden soll. Wenn gelöscht werden soll, dann neu verlinken und Objekt löschen. |
| **Regel** | Wenn Archiv, Verzeichnis oder Datei vorhanden ist, dann Aktion ausführen. |
| **Nachbedingungen**   | Das Objekt (Archiv, Verzeichnis, Datei) wurde gelöscht. |

|      Use Case         | List |
|:--------------------- |:---- |
| **Aktor**             | Anwender |
| **Ziel**              | Es soll der gesamte Dateibaum eines Archivs zu einem bestimmten Zeitpunk auf STDOUT ausgegeben werden. |
| **Vorbedingungen**    | Es muss ein auszugebendes Archiv zu einem gegebenen Zeitpunkt vorhanden sein.  |
| **Interaktionsfolge** | Es werden rekursiv Verzeichnisse, Dateien und Links (Verknüpfungen) ausgegeben. |
| **Nachbedingungen**   | Auflistung des Dateibaums eines Archivs auf STDOUT. |