# SSRQ Druckbände – TEI-XML pro Stück

TEI-XML der Stücke aus den gedruckten Bänden der Sammlung Schweizerischer Rechtsquellen (SSRQ), erzeugt aus der Neuerkennung der Druckbände (OCR, Gliederung, Register). Ein Ordner pro Band, eine Datei pro Stück, dazu `index.tsv` (Datei, idno, Stück-Id, Nummer, übergeordnetes Stück, Titel).

- Die Dateien folgen dem TEI-Schema der SSRQ (1.10.0) und sind gegen dessen RelaxNG validiert. Von den Schematron-Regeln sind zwei nicht erfüllt, weil der Druck die Angaben nicht liefert: `tei:bindingDesc` in `tei:physDesc` und `tei:adminInfo`, wenn keine `tei:physDesc` vorliegt.
- Die Texte sind maschinell erkannt und nicht von Hand korrigiert. Lesefehler sind möglich.
- Zu lesen und zu durchsuchen: https://thodel.github.io/ssrq_print_pages/ (jede Stückseite verlinkt ihre Datei hier).

Lizenz: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
