# Excel naar SVG voor laser

Sleep een Excel-bestand (`.xlsx`) in de tool en hij zet de celranden om in snijlijnen in een SVG, op ware maat in millimeters. Klaar om in LaserGRBL te laden en uit te snijden met bijvoorbeeld een Sculpfun-lasersnijder.

Handig voor TOA-toetsen en ander knipwerk dat nu nog met de hand uit Excel wordt geknipt.

## Gebruik

1. Open `index.html` in je browser, of open de pagina via GitHub Pages.
2. Sleep een `.xlsx`-bestand in het vak, of klik om een bestand te kiezen.
3. Kies per lijndikte en randkleur wat er meegesneden wordt, bijvoorbeeld alleen een dikke omtrek.
4. Kies de maat: werkelijke Excel-maat, passend op A4 staand/liggend, of een eigen breedte.
5. Download de SVG en open hem in LaserGRBL.

Alles gebeurt lokaal in de browser: het Excel-bestand wordt nergens geüpload.

## Hoe het werkt

- De tool leest de echte kolom­breedtes en rijhoogtes uit het Excel-bestand.
- Gedeelde randen tussen cellen worden één lijn, zodat er niets dubbel wordt gesneden.
- Optioneel kan de celtekst mee worden geëxporteerd.
- Er zit een voorbeeldraster in de tool om direct mee te proberen.

## Voorbeeld

`examples/Book-voorbeeld-A1-D5.svg` is de omzetting van het voorbeeldbestand: Blad1 A1:D5, 11 samengevoegde snijlijnen, 67,7 × 26,5 mm op ware grootte.

## Veilig snijden

Controleer altijd eerst de maat en de snijlijnen in LaserGRBL met een proefstukje, en snijd nooit onbeheerd. Let op ventilatie en brandveiligheid, zeker bij papier en karton.
