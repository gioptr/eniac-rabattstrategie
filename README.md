# 🏷️ ENIAC Rabattstrategie – Datenanalyse

**Helfen Rabatte dem Wachstum, oder verschenkt der Online-Händler ENIAC damit Marge?**
Datenanalyse mit Python für einen Streit zwischen Marketing (mehr Rabatte) und Vorstand (Sorge um die Premium-Positionierung). Projekt aus der Weiterbildung *Data Analytics & AI* an der WBS Coding School (Sep. 2026).

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square)
![Google Colab](https://img.shields.io/badge/Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)

![Black Friday](images/07_black_friday.png)

## 🎯 Kernergebnisse

- **Rabatt ist der Normalzustand, kein Aktionsinstrument:** 88 % des Katalogs sind rabattiert, 92 % aller verkauften Positionen gehen mit Rabatt raus.
- **Tiefe Rabatte bringen kaum Geld:** Rabatte über 30 % machen 22 % der Positionen aus, aber nur 6 % des Umsatzes. 45 % des Umsatzes entstehen bei 1–10 % Rabatt.
- **Ein Tag schlägt einen Monat:** Black Friday bringt das 32-fache eines normalen Tages, bei nur rund 5 Prozentpunkten mehr Rabatt. Der November trägt 24 % des Jahresumsatzes.
- **Geräte machen den Umsatz, Zubehör die Masse:** Geräte = 31 % der Positionen, aber 67 % des Umsatzes.
- **Der „Umsatzeinbruch“ im März 2017 ist ein Datenfehler:** 26 % der Bestellungen hingen im Status „Pending“ fest.

**Empfehlung:** Rabatte auf Black Friday und das Jahresende konzentrieren, tiefe Dauerrabatte zurückfahren und die Marge bei Premium-Geräten schützen. Dazu sechs konkrete Vorschläge, wie ENIAC die Datenqualität verbessern kann.

## 🔍 Vorgehen

| Notebook | Inhalt |
|---|---|
| [`01_data_exploration`](notebooks/01_data_exploration.ipynb) | Vier Tabellen (orders, orderlines, products, brands) systematisch geprüft, 22 Datenqualitätsprobleme dokumentiert, noch nichts verändert |
| [`02_data_cleaning`](notebooks/02_data_cleaning.ipynb) | Jedes Problem mit Vorher/Nachher-Beleg bereinigt: Duplikate, kaputte Preisformate, Excel-zerstörte Codes, Validierung gegen den Bestellbetrag |
| [`03_business_questions`](notebooks/03_business_questions.ipynb) | Sechs Fragen des Vorstands beantwortet, jeweils mit Zahl, Diagramm und Einordnung |

Besonderheit: Die Aktionspreis-Spalte war unzuverlässig. Deshalb gibt es zwei Sichten auf Rabatt, den **angebotenen** (Katalog) und den **tatsächlich gewährten** (bezahlter Preis vs. Listenpreis). Außerdem habe ich eine neue **zweistufige Produkt-Kategorisierung** entwickelt (4 Gruppen, 17 Kategorien), weil die vorhandene Typ-Spalte unbrauchbar war.

## 📊 Ausgewählte Diagramme

<p>
  <img src="images/03_rabattstufen_umsatz.png" width="49%" alt="Umsatz nach Rabattstufe">
  <img src="images/09_gruppen_umsatz.png" width="49%" alt="Umsatz nach Produktgruppe">
</p>
<p>
  <img src="images/06_monatsumsatz.png" width="49%" alt="Umsatz pro Monat">
  <img src="images/10_datenqualitaet_pending.png" width="49%" alt="Datenqualität: Status-Bug">
</p>

Alle 11 Diagramme liegen im Ordner [`images/`](images/).

## ▶️ Reproduzieren

Die Notebooks laufen in Google Colab oder Jupyter. Sie laden die Rohdaten direkt über die Download-Links im Setup-Abschnitt. Notebook 3 ist eigenständig lauffähig und wendet die Bereinigung aus Notebook 2 kompakt noch einmal an.

## 👤 Mein Beitrag

Teamprojekt zusammen mit [Tim Maximilian Ernst](https://github.com/Tim-M-Ernst). Die Analyse in diesem Repo, also alle drei Notebooks, die Kategorisierung und die 11 Diagramme, habe ich erstellt.
