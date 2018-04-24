# Vedení kuchyně
Aplikace slouží pro správu receptů, potřebných surovin, skladových zásob, plánování jídel a nákupů surovin.

## Název týmu
Senior Java Developers

## Seznam členů týmu
1. Marek Pospíšil
2. Tibor Vondrášek
3. Petr Pánek
4. Štěpán Bartoš

## Seznam úkolů
* vytvoření UseCase modelu ---> Tibor Vondrášek/Marek Pospíšil/Petr Pánek
* vytvoření ClassDiagramu ---> Petr Pánek
* návrh databáze ---> Štěpán Bartoš
* návrh uživatelského prostředí ---> Petr Pánek/Tibor Vondrášek/Marek Pospíšil
* vytvoření databáze ---> Štěpán Bartoš
* naplnění databáze testovými daty ---> Štěpán Bartoš 
* implementace databáze - třída DBUtil ---> Petr Pánek
* implementace tříd Jidelnicek, KnihaReceptu, Sklad ---> Petr Pánek
* implementace tříd Jidlo, Recept Potravina ---> Marek Pospíšil/Štěpán Bartoš
* implementace tříd jednotlivých controllerů ---> Tibor Vondrášek/Petr Pánek
* vytvoření pohledů jednotlivých obrazovek, Scene Builder ---> Tibor Vondrášek/Marek Pospíšil

## Použité konvence
* velké první písmeno u pojmenování  tříd
* konstanty velkými písmeny, odděleny podtržítkem
* pojmenování interfacu se skládá z "I" + jméno interfacu
* využívání camelCase notace při pojmenování proměnných a jmen metod
* v každém souboru pouze jedna třída
* třída začíná import statementy
* následně popis třídy v JavaDOC
* následuje tělo třídy
* tělo třídy začíná atributy
* následuje konstruktor třídy
* následují metody
* jedna deklarace proměnné na řádek
* jeden statement na řádek
* deklarace proměnných na začátku metod
* viz.: [dokumentace](http://www.oracle.com/technetwork/java/codeconventions-150003.pdf)

## Use Case diagram
![Use Case diagram](https://github.com/petrpanek/VedeniKuchyne/blob/master/docpics/UseCaseKuchyne.png)

## Class diagram
### Package logika
![Package logika](https://github.com/petrpanek/VedeniKuchyne/blob/master/docpics/logikaClassDiagram.png)

### Package UI
![Package UI](https://github.com/petrpanek/VedeniKuchyne/blob/master/docpics/uiClassDiagram.png)

### Package util
![Package util](https://github.com/petrpanek/VedeniKuchyne/blob/master/docpics/dbUtilClassDiagram.png)

## Struktura databáze
![Struktura databáze](https://github.com/petrpanek/VedeniKuchyne/blob/master/docpics/diagramDatabaze.png)

## Návrh uživatelského rozhraní
### Stránka s recepty
![Recepty](https://github.com/petrpanek/VedeniKuchyne/blob/master/docpics/recepty.png)

### Stránka s potravinami
![Potraviny](https://github.com/petrpanek/VedeniKuchyne/blob/master/docpics/recepty.png)

### Stránka s kalkulací jídel
![Kalkulace](https://github.com/petrpanek/VedeniKuchyne/blob/master/docpics/jidla.png)

### Stránka pro přidávání
![Přidání](https://github.com/petrpanek/VedeniKuchyne/blob/master/docpics/pridej.png)

### Stránka pro úpravy
![Úprava](https://github.com/petrpanek/VedeniKuchyne/blob/master/docpics/uprav.png)

### Stranka pro odebírání
![Odebrání](https://github.com/petrpanek/VedeniKuchyne/blob/master/docpics/smaz.png)