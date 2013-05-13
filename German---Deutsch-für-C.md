# Deutscher Wiki - Teil für Laby und die Sprache C

## Befehlsübersicht

    void links();

**Aufruf:**
**_links();_**

**Beschreibung:**
Die Ameise dreht sich nach links.

**Rückgabewert:**
Keiner


***

    void rechts();

**Aufruf:**
**_rechts();_**

**Beschreibung:**
Die Ameise dreht sich nach rechts.

**Rückgabewert:**
Keiner

***

    void vorwarts();

**Aufruf:**
**_vorwarts();_**

**Beschreibung:**
Die Ameise geht Feld nach vorne, wenn es möglich ist.

**Rückgabewert:**
Keiner

***

    void aufheben();

**Aufruf:**
**_aufheben();_**

**Beschreibung:**
Die Ameise hebt einen Stein auf, wenn er direkt vor ihr liegt.

**Rückgabewert:**
Keiner

***
    void ablegen();

**Aufruf:**
**_ablegen();_**

**Beschreibung:**
Die Ameise legt denn Stein ab, wenn das Feld vor ihr frei ist.

**Rückgabewert:**
Keiner

**Weiter Infos:**
Ist auf dem Feld vor der Ameise ein großes Spinnennetz, wird diese zerstört. Wenn der Stein wieder angehoben wird, kann auf das Feld ohne Gefahr betreten werden.

***

    void entkommen();

**Aufruf:**
**_entkommen();_**

**Beschreibung:**
Die Ameise benutzt die Tür die direkt vor ihr sein muss, um den Raum zu verlassen.

**Rückgabewert:**
Keiner

**Weiter Infos:**
Sie darf dabei aber keinen Stein tragen.

***

    void sage();

**Aufruf:**
**_sage(char*);_**
z.B.: sage("Hallo Spieler.");

**Beschreibung:**
Gibt den übergebenen String aus und hängt immer einen Zeilenumbruch (\n) an.

**Rückgabewert:**
Keiner

***

    schau();

**Aufruf:**
**_schau();_**

**Beschreibung:**
Die Ameise schaut auf das Feld vor sich.

**Rückgabewert:**
  Leer
  Wand
  Stein
  Netz
  Ausgang
  Unbekannt
  
**Weiter Infos:**
  Kleines Netz wird als Leer erkannt.
  Gebrochene Steine werden als Leer erkannt.


