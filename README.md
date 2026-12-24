# Duskbound — downloads

**Duskbound** is een realistisch survival- en basisbouwspel voor Windows, gemaakt in Godot 4 door Ltgnetwork (België). Het spel is nog een **prototype** in ontwikkeling.

Deze repo bevat alleen de Windows-builds en release-info. De broncode staat hier niet.

## Downloaden en updaten

1. Download **DuskboundLauncher.exe** van de [nieuwste release](https://github.com/LTGmaster/duskbound-releases/releases/latest).
2. Zet de launcher in een eigen map, bijvoorbeeld `C:\Games\Duskbound\`.
3. Start de launcher. Hij kijkt of er een nieuwere versie is, downloadt en installeert die in de submap `game\` en controleert de SHA256.
4. Klik op **Spelen**.

Bij een volgende versie hoef je niets opnieuw te installeren: de launcher werkt het spel zelf bij. Saves en instellingen blijven staan; die staan in `%APPDATA%\Godot\app_userdata\Duskbound Proto\`.

Je kunt de zip van het spel ook rechtstreeks downloaden en uitpakken. Dan moet je bij elke nieuwe versie zelf opnieuw downloaden.

## Controle

Elke release bevat `SHA256SUMS` met de SHA256 van de bestanden. `latest.json` is het manifest dat de launcher leest (versie, bestand, grootte, SHA256).
