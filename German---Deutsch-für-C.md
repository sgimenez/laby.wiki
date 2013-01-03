# Deutscher Wiki - Teil für Laby und die Sprache C

## Befehlsübersicht

### void links();
Aufruf:
**links();**

Beschreibung:
Die Ameise dreht sich nach links.

Rückgabewert:
Keiner


***
### void rechts();
Aufruf:
**rechts();**

Beschreibung:
Die Ameise dreht sich nach rechts.

Rückgabewert:
Keiner

***
### void vorwarts();
Aufruf:
**vorwarts();**

Beschreibung:
Die Ameise geht Feld nach vorne, wenn es möglich ist.

Rückgabewert:
Keiner

***
### void aufheben();
Aufruf:
**aufheben();**

Beschreibung:
Die Ameise hebt einen Stein auf, wenn er direkt vor ihr liegt.

Rückgabewert:
Keiner

***
### void ablegen();
Aufruf:
**ablegen();**

Beschreibung:
Die Ameise legt denn Stein ab, wenn das Feld vor ihr frei ist.

Rückgabewert:
Keiner

Weiter Infos:
Ist auf dem Feld vor der Ameise ein großes Spinnennetz, wird diese zerstört. Wenn der Stein wieder angehoben wird, kann auf das Feld ohne Gefahr betreten werden.

***
### void entkommen();
Aufruf:
**entkommen();**

Beschreibung:
Die Ameise benutzt die Tür die direkt vor ihr sein muss, um den Raum zu verlassen.

Rückgabewert:
Keiner

Weiter Infos:
Sie darf dabei aber keinen Stein tragen.

***
### void sage();
Aufruf:
**sage(char*);**
z.B.: sage("Hallo Spieler.");

Beschreibung:
Gibt den übergebenen String aus und hängt immer einen Zeilenumbruch (\n) an.

Rückgabewert:
Keiner

***
### schau();
Aufruf:
**schau();**

Beschreibung:
Die Ameise schaut auf das Feld vor sich.

Rückgabewert:
  Leer
  Wand
  Stein
  Netz
  Ausgang
  Unbekannt
  
Weiter Infos:
  Kleines Netz wird als Leer erkannt.
  Gebrochene Steine werden als Leer erkannt.


