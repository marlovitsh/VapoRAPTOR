# Rezeptbibliothek

[JSON-Katalog](library.json) · [Aromenbibliothek](../aromas/)

Öffentliche Beispielmischungen für die Simulation, noch nicht am Gerät erprobt. Die Gruppen sind Beispiele. Alle Anteile einschliesslich Reinluft ergeben 100 %. Die Zeit ist die gesamte Rezeptdauer. Der Luftstrom ist ein Reglerwert in Prozent.

## Gruppen

- **Bar Zürich** — [Inselabend](#island), [Kirschholz & Kaffee](#cherrywood), [Pfirsich & Melone](#peach), [Zitrusgarten](#citrus-garden)
- **Bartender Marco** — [Beeren & Rose](#berry-rose), [Kaffee & Toffee](#coffee-toffee), [Minze & Ingwer](#mint-ginger)
- **Blüten & Beeren** — [Beeren & Rose](#berry-rose), [Litschi & Lavendel](#lychee), [Vier Jahreszeiten](#four)
- **Dessert** — [Kaffee & Toffee](#coffee-toffee), [Kirschholz & Kaffee](#cherrywood)
- **Rauch & Holz** — [Eiche & Vanille](#oak-vanilla), [Kirschholz & Kaffee](#cherrywood)
- **Signature Cocktails** — [Eiche & Vanille](#oak-vanilla), [Vier Jahreszeiten](#four), [Zitrusgarten](#citrus-garden)
- **Tropisch** — [Inselabend](#island), [Litschi & Lavendel](#lychee), [Pfirsich & Melone](#peach)
- **Zitrus & Kräuter** — [Minze & Ingwer](#mint-ginger), [Vier Jahreszeiten](#four), [Zitrusgarten](#citrus-garden)

## Rezepte

<a id="citrus-garden"></a>

### Zitrusgarten

Italienische Zitrone 35 % · Rosmarin 15 % · Grapefruit 20 % · Reinluft 30 %

3.5 s · Luftstrom 65 % · Bar Zürich / Signature Cocktails / Zitrus & Kräuter

<a id="berry-rose"></a>

### Beeren & Rose

Beerenmix 45 % · Rose 10 % · Vanille 15 % · Reinluft 30 %

3 s · Luftstrom 55 % · Bartender Marco / Blüten & Beeren

<a id="island"></a>

### Inselabend

Ananas 35 % · Kokosnuss 20 % · Maracuja 15 % · Reinluft 30 %

3.5 s · Luftstrom 60 % · Bar Zürich / Tropisch

<a id="mint-ginger"></a>

### Minze & Ingwer

Gartenminze 30 % · Ingwer 15 % · Zitronengras 20 % · Reinluft 35 %

3 s · Luftstrom 60 % · Bartender Marco / Zitrus & Kräuter

<a id="oak-vanilla"></a>

### Eiche & Vanille

Eichenrauch 15 % · Vanille 35 % · Zimt 10 % · Reinluft 40 %

4 s · Luftstrom 60 % · Signature Cocktails / Rauch & Holz

<a id="coffee-toffee"></a>

### Kaffee & Toffee

Kaffee 40 % · Karamell-Toffee 20 % · Bourbonvanille 10 % · Reinluft 30 %

3.5 s · Luftstrom 60 % · Bartender Marco / Dessert

<a id="lychee"></a>

### Litschi & Lavendel

Litschi 45 % · Lavendel 10 % · Reinluft 45 %

3 s · Luftstrom 55 % · Blüten & Beeren / Tropisch

<a id="cherrywood"></a>

### Kirschholz & Kaffee

Kirschholzrauch 15 % · Kaffee 35 % · Vanille 15 % · Reinluft 35 %

3.5 s · Luftstrom 65 % · Bar Zürich / Rauch & Holz / Dessert

<a id="peach"></a>

### Pfirsich & Melone

Pfirsich 40 % · Melone 20 % · Reinluft 40 %

3 s · Luftstrom 55 % · Bar Zürich / Tropisch

<a id="four"></a>

### Vier Jahreszeiten

Bergamotte 20 % · Erdbeere 25 % · Gartenminze 10 % · Vanille 10 % · Reinluft 35 %

4 s · Luftstrom 65 % · Signature Cocktails / Blüten & Beeren / Zitrus & Kräuter

## Datenformat

Jedes Rezept hat eine stabile `id` und wird nur einmal gespeichert. `groups` enthält alle Gruppennamen. `mix` ordnet bis zu vier Produkt-IDs aus der [Aromenbibliothek](../aromas/library.json) ihre Prozentwerte zu. `air` steht für Reinluft, `flow` für Luftstrom und `ms` für Millisekunden. Beim Ergänzen auch die Gruppenlinks oben aktualisieren.
