(German: Hasn't been translated yet)

1. Benutzer gehören zu einem Team. Von einem Benutzer werden übliche Kontaktdaten gespeichert, wobei ein encrypted Key zur Authentifizierung genutzt werden soll. Zur besseren Anzeige kann (aber muss nicht) er auch einen Nickname haben, und es soll klar sein, welche Sprache er spricht (Deutsch, Englisch) Ein Benutzer kann in genau einem Team sein und hat dort eine Rolle. Es soll ersichtlich sein, wann der Benutzer zuletzt eine Anmeldung getätigt hat. Ein Benutzer kann auch Entwickler sein, was durch einen true/false Wert dargestellt werden soll. Dieser Wert soll aber nur mit speziellen Berechtigungen gesetzt werden können. Wenn ein Benutzer in einem Team ist, muss er eine Rolle haben.

2. Ein Benutzer, welcher keinem Team zugeordnet ist, kann etweder eines erstellen oder durch die Eingabe eines Einladungs-Codes einem bestehenden Team beitreten. 

3. Ein Einladungs-Code besteht aus einer zufällig generierten Zeichenfolge. Es muss klar sein, wer den Code erstellt hat, für wen der Code gedacht ist (E-Mail), welchem Team der Eingeladene beitreten soll und welche Rolle ihm zugewiesen wird. Nur Teamleiter sollen Einladungen erstellen können, ansonsten sind sie ungültig. Eine Einladung soll nach 24h ablaufen.

4. Ein Team besteht aus mindestens einem Benutzer, welcher das Team erstellt hat (Inhaber). Ein Team hat einen Titel und eine Beschreibung, sowie einen true/false Wert, welcher aussagt, ob der Plan des Teams öffentlich einsehbar sein soll. Ein Team hat mindestens eine Rolle.

5. Eine Rolle gehört zu genau einem Team. Eine Rolle hat einen Titel und eine Beschreibung und einen true/false Wert zur Bestimmung, ob die Rolle Admin/Teamleiter-Rechte hat oder nicht. 

6. Ein Team hat mindestens eine Tageszeit. Diese besteht aus einem Titel, einer Abkürzung, welche maximal 5 Stellen lang sein darf, und einer Beschreibung. Zusätzlich hat eine Tageszeit eine bestimmte Position, welche pro Team nur einmal existieren darf. EIne Tageszeit kann nicht gelöscht, sondern nur deaktiviert werde.

7. Ein Team hat mindestens eine Schicht. Diese hat einen Titel, eine Farbe (HEX=6 Stellen), eine Beschreibung und eine Eigenschaft, welche entscheidet ob sie deaktiviert ist (wie eine Tageszeit).  

8. Ein Einsatz (assignment) besteht aus einer Tageszeit, einer Schicht und einem Benutzer. Es enthält auch das Datum, wann der Einsatz stattfindet. Zusätzlich kann eine Notiz zu einem Einsatz verfasst werden, und es soll ersichtlich sein, wer den Eintrag erstellt hat. 

9. Ein Einsatz kann nur bestehen, wenn er eine Schicht hat, oder eine Notiz, oder beides. 
