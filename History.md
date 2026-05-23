**2026-05-23**

# Zusammenfassung der aktuellen Pascal-Dokumentations-Engine

## Projektziel

Es wird eine eigene Dokumentations-Engine ähnlich Doxygen entwickelt:

* Sprache: Pascal / Object Pascal / Delphi
* Basis:

  * ANTLR4
  * Python
  * Visitor Pattern
  * HTML-Ausgabe
* Ziel:

  * HTML-Dokumentation erzeugen
  * später PDF
  * Dark-Mode
  * TreeView Sidebar
  * Typ-Verlinkungen
  * Doxygen-artige Kommentare

---

# Aktueller Stand

## Lexer / Parser

### Unterstützte Konstrukte

Folgende Pascal-Konstrukte werden bereits erkannt:

```pascal
program
const
var
type
class
record
array
set
constructor
destructor
procedure
function
property
```

---

## Unterstützte Typen

### Klassen

```pascal
TPerson = class(TObject)
```

### Records

```pascal
TPoint = record
  X: Integer;
  Y: Integer;
end;
```

### Arrays

```pascal
TIntArray = array[0..10] of Integer;
```

### Sets

```pascal
TCharSet = set of Char;
```

---

# Dokumentations-Kommentare

## Unterstützte Kommentarformen

```pascal
(**!
 * @brief ...
 *)

{**!
 * @brief ...
 *}
```

---

# Unterstützte Doxygen-Kommandos

## @brief

Kurze Beschreibung.

Beispiel:

```pascal
(**!
 * @brief Speichert Daten
 *)
procedure Save;
```

---

## @param

Mehrfach erlaubt.

Beispiel:

```pascal
(**!
 * @param S1 string 1
 * @param S2 string 2
 *)
procedure Save(S1: string; S2: string);
```

HTML-Ausgabe:

* eingerückt
* kleiner Schriftgrad
* nicht fett

---

## @return

Beispiel:

```pascal
(**!
 * @return string - Name
 *)
function GetName: string;
```

HTML:

* eingerückt
* kleiner Schriftgrad
* nicht fett

---

## @note

Gelber Hinweisblock.

---

## @info

Grüner Hinweisblock.

---

## @warn

Roter Warnblock.

---

# HTML-Ausgabe

## Layout

Dark-Mode ähnlich Doxygen.

### Links

Links sind weiß gestylt.

---

# Klassen-Seiten

Für jede Klasse wird erzeugt:

```text
TPerson.html
```

---

# Member-Sektionen

## Public Methods

Tabellarische Übersicht.

---

## Public Properties

Tabellarische Übersicht.

---

## Public / Private Fields

Tabellarische Übersicht.

---

# Constructors / Destructor

Ctor/Dtor werden getrennt angezeigt:

```text
Constructors and Destructor
```

Normale Methoden:

```text
Member Function Documentation
```

---

# Member Function Documentation

* multiline Signaturen
* eingerückt
* Syntax Highlighting
* Parameter untereinander
* Funktions-Schlüsselwörter grün

---

# Anchors / Links

Alle Member besitzen Anchors:

```html
#tperson_save
#tperson_create
```

Obere Tabellen verlinken auf die unteren Dokumentations-Blöcke.

---

# Typ-Verlinkungen

Parameter- und Rückgabetypen werden automatisch verlinkt.

Beispiel:

```pascal
procedure Point(A: TPoint; B: TPoint);
```

wird zu:

```html
<a href="TPoint.html">TPoint</a>
```

Funktioniert für:

* Klassen
* Records
* Arrays
* Sets

---

# Constants

## Unterstützt

```pascal
const
  PI_VALUE = 3.1415;
  APP_NAME = 'MyApp';
  APP_VERSION = $1001;
```

Auch mit Inline-Dokumentation:

```pascal
PI_VALUE = 3.1415; (**! @brief PI *)
```

---

# Constants-Sektion

Auf `index.html`:

```text
Constants
```

mit Anchors:

```html
#const_pi_value
```

---

# Sidebar / TOC

## Aktueller Stand

Es existiert eine dynamische Sidebar mit:

* echter TreeView
* einklappbaren Nodes
* Splitter
* Resize per Maus
* Buch-Icons
* Page-Icons

---

# Sidebar-Inhalt

## Klassen

Mit Unterpunkten:

* Fields
* Properties
* Constructors
* Destructors
* Functions
* Procedures

---

## Records

---

## Arrays

---

## Sets

---

## Constants

Jetzt korrekt auf aktuelle Seite verlinkt:

```text
TPerson.html#const_pi_value
```

statt immer `index.html`.

---

# TreeView

Technik:

* HTML/CSS/JavaScript
* keine statische Sidebar mehr
* echte dynamische Navigation

---

# Splitter

Zwischen:

* TOC
* Content

Resizable per Maus.

---

# Index Page

## Alphabetisches Register

A–Z Register vorhanden.

Für:

* Classes
* Records
* Arrays
* Sets
* Constants

---

# Wichtige Python-Methoden

## Type Linking

```python
build_type_links()
link_known_types()
```

---

## Anchor-Erzeugung

```python
make_member_anchor()
```

---

## TreeView

```python
write_sidebar()
write_tree_group()
write_member_tree_group()
write_treeview_script()
```

---

# Noch offene/geplante Features

## Globals

Globale `var`-Variablen sollen noch dokumentiert werden.

---

## Enum-Support

Noch nicht implementiert.

---

## Interface-Support

Noch nicht implementiert.

---

## Generics

Noch nicht implementiert.

---

## Inheritance-Diagramme

Noch nicht implementiert.

---

## PDF-Export

Experimentiert mit:

* QtWebEngine
* printToPdf()

WeasyPrint verworfen wegen DLL-Problemen unter Windows.

---

# Wichtige Erkenntnisse

## ANTLR Problem

`otherToken` darf NICHT echte Typdefinitionen verschlucken.

---

## Doppeldefinitionen in Python

Eine zweite Methode überschreibt die erste vollständig.

Das war Ursache dafür, dass die alte statische Sidebar die neue dynamische Sidebar überschrieben hat.

---

# Beispiel-Testdatei

Aktueller Test:

```pascal
program TestUnit;

const
  PI_VALUE    = 3.1415;
  APP_NAME    = 'MyApp';
  APP_VERSION = $1001;

var
  score_board : Integer;

TPoint = record
  X: Integer;
  Y: Integer;
end;

TIntArray = array[0..10] of Integer;
TCharSet  = set of Char;

type
  TPerson = class(TObject)
  private
    FName: string;
  public
    constructor Create;
    destructor Destroy; override;

    procedure Save(S1: string; S2: string); virtual;
    function GetName: string;
    property Name: string read FName write FName;
  end;

begin
end.
```
