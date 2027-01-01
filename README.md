# Duskbound — downloads

**Duskbound** is een realistisch survival- en basisbouwspel voor Windows, gemaakt in Godot 4.7.2 door Ltgnetwork (België). Het spel is nog een **prototype** in ontwikkeling.

Deze repo bevat alleen de Windows-builds, de launcher en de release-info. De broncode staat hier niet.

**Huidige versie: v0.7.4** (visuele verbeteringen).

## Downloaden

[Download DuskboundLauncher.exe](https://github.com/LTGmaster/duskbound-releases/releases/latest/download/DuskboundLauncher.exe)

Die link wijst altijd naar de launcher op de nieuwste release.

1. Zet `DuskboundLauncher.exe` in een eigen map, bijvoorbeeld `C:\Games\Duskbound\`.
2. Start de launcher. Staat het spel er nog niet, klik dan op **Installeren**. De launcher downloadt de nieuwste versie, controleert de SHA256 en zet het spel in de submap `game\`.
3. Klik op **Spelen**. Dat start `game\DuskboundProto.exe`.

Laat `libterrain.windows.release.x86_64.dll` naast `DuskboundProto.exe` staan.

## Updaten

Bij een volgende versie hoef je niets opnieuw te installeren. Start de launcher: hij meldt als er een nieuwere versie op GitHub staat, en je werkt bij met **Bijwerken**. Een update vervangt de spelmap pas als de nieuwe versie volledig gedownload, gecontroleerd en uitgepakt is.

Saves en instellingen blijven bij een update staan. Die staan in `%APPDATA%\Godot\app_userdata\Duskbound Proto\`.

Zonder internet kun je de al geïnstalleerde versie gewoon spelen.

Je kunt de zip van het spel ook rechtstreeks van de [releases](https://github.com/LTGmaster/duskbound-releases/releases) downloaden en uitpakken. Dan moet je bij elke nieuwe versie zelf opnieuw downloaden en uitpakken.

## Wat staat er bij een release

| Bestand | Waarvoor |
|---|---|
| `DuskboundLauncher.exe` | De launcher en updater |
| `Duskbound_vXXX.zip` | De Windows-build van het spel |
| `latest.json` | Het manifest dat de launcher leest: versie, bestand, grootte en SHA256 |
| `SHA256SUMS` | De SHA256 van de bestanden bij die release |

## Releases

- [v0.7.4](https://github.com/LTGmaster/duskbound-releases/releases/tag/v0.7.4) — visuele verbeteringen
- [v0.7.3](https://github.com/LTGmaster/duskbound-releases/releases/tag/v0.7.3) — nieuwe interface
- [v0.7.2](https://github.com/LTGmaster/duskbound-releases/releases/tag/v0.7.2) — unieke wereld, inventaris, bouwen en verdediging
- [v0.7.1](https://github.com/LTGmaster/duskbound-releases/releases/tag/v0.7.1) — nieuwe modellen voor kampen en auto-turret
- [v0.7.0](https://github.com/LTGmaster/duskbound-releases/releases/tag/v0.7.0) — Fase 6 & 7: vijanden, kampen, raids, co-op en dedicated server
- [v0.5.11](https://github.com/LTGmaster/duskbound-releases/releases/tag/v0.5.11) — regen onder daken, muis in menu's, speeltest-fixes en grondkabels
- [v0.5.10](https://github.com/LTGmaster/duskbound-releases/releases/tag/v0.5.10) — UI-materiaaleffecten, grond v2 en automatische schermresolutie
- [v0.5.9](https://github.com/LTGmaster/duskbound-releases/releases/tag/v0.5.9) — karakterscherm v2
- [v0.5.8](https://github.com/LTGmaster/duskbound-releases/releases/tag/v0.5.8) — hoofdmenu en menu-opzet
- [v0.5.7](https://github.com/LTGmaster/duskbound-releases/releases/tag/v0.5.7) — fix opstartcrash Windows en afsluiten via het vensterkruisje

Windows-test v0.7.4: ok op LTGBeast, getest: hoofdmenu v0.7.4 en netjes afsluiten.
