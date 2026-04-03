# Installation

## Voraussetzungen
- Python 3.x
- Git
- ANTLR4 Java Tooling
- PyQt5 und optional PyQtWebEngine

## Typischer Ablauf
1. Repository klonen
2. Virtuelle Umgebung anlegen
3. Abhängigkeiten installieren
4. Parser erzeugen
5. Runner starten

## Beispiel
```bash
git clone https://github.com/paule32/dBase2Many.git
cd dBase2Many
python -m venv venv
venv\\Scripts\\activate
pip install -r requirements.txt
```

## Parser erzeugen
Die Grammatikdateien sollten getrennt nach Sprache erzeugt werden, z. B. für dBase, Pascal, C/C++ und LISP jeweils mit eigenem Batch-Skript.
