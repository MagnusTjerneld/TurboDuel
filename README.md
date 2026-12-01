# Turbo Duel

Racingspel i retrostil, sett snett ovanifrån, med en handkonsol på skärmen. Små bilar på stora banor med hopp, broar, genvägar och rörliga hinder. Installeras som app (PWA) och fungerar utan konton. Två spelare över nätet kommer senare.

## Banor

| Bana | Underlag | Det speciella |
|---|---|---|
| Arena | Grus | Lera, vattenpölar, hopp och en grusgenväg med en grop; glidande block |
| Ringen | Asfalt och gräs | Åtta med bro och tunnel, damm, plankgenväg över dammen, tåg vid järnvägsövergången |
| Frost | Snö och is | Frusen sjö med isvakar, isgenväg med markeringspinnar som lossnar, snöplog |

Genvägar räknas bara när man kör hela vägen igenom dem. Datorbilarna väljer själva om de tar en genväg, en gång per varv.

## Inställningar

Under INSTÄLLNINGAR: volym för motor och ljudeffekter, HJÄLP (AV, NORMAL eller MYCKET), vy (HANDKONSOL eller HANDKONTROLL), språk (svenska eller engelska), utseende (FÄRG eller KLASSISK) och knappar (STANDARD eller OMVÄNDA A/B). Valen sparas på telefonen. Bästa varv och bästa lopp sparas per bana.

Hjälpen ger mer grepp i sidled, mjukare styrning med knappar och en lätt rätning mot vägens riktning när man kör nästan rakt. Bilen styrs aldrig åt en.

## Kontroller

På skärmen: vänster och höger på styrkorset styr (hela vänstra delen av konsolen är träffyta under lopp), A gasar och B bromsar eller backar (upp och ned på styrkorset gör samma sak med tangentbord och handkontroll). START pausar, LJUD slår av och på ljudet.

Tangentbord: piltangenterna styr, X eller mellanslag gasar, Z bromsar, Enter pausar, Esc backar i menyerna.

Bluetooth- eller USB-handkontroller fungerar via webbläsarens Gamepad-stöd (standardlayout), efter knapparnas placering:

| Knapp | I spelet | I menyn |
|---|---|---|
| Styrkors vänster/höger, vänster spak | Styr (spaken steglöst) | Flytta markören |
| Höger knapp (A), övre knapp, R1 | Gas | Välj |
| Nedre knapp (B), vänster knapp, L1 | Broms och back | Tillbaka |
| Höger avtryckare (R2), styrkors upp | Gas | |
| Vänster avtryckare (L2), styrkors ned | Broms och back | |
| Start | Paus | Huvudknappen |
| Select / Back | Ljud på/av | Ljud på/av |

Vissa kontroller rapporterar A och B efter etikett i stället för plats. Välj då KNAPPAR: OMVÄNDA A/B under INSTÄLLNINGAR. Vyn HANDKONTROLL är gjord för kontroller som täcker telefonens nedre halva: skärmen ligger i övre halvan och inga knappar ritas.

## Publicera

Allt är statiska filer. Kräver HTTPS för att kunna installeras som app.

**GitHub Pages:** publiceras av `.github/workflows/pages.yml` vid varje push till `main`. Engångsinställning: Settings → Pages → Source: GitHub Actions.

## Uppdatera

Ändra `VER` i `index.html` och `VERSION` i `sw.js` vid varje ändring. Appen letar efter en ny version varje gång den kommer fram på skärmen (och var 30:e minut) och laddar om sig själv när spelaren är på titelskärmen eller i huvudmenyn, aldrig mitt i ett lopp. Versionen syns under INSTÄLLNINGAR.

## Licens

Koden är licensierad under [MIT](LICENSE). Typsnitten Press Start 2P och Rubik (SIL Open Font License 1.1) har egna licenser, se `fonts/`.
