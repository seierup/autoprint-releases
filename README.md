# AutoPrint

Windows-program der henter PDF-printjobs fra en printkø og udskriver dem på en lokal printer. Udviklet af Seierup & Co.

## Hvad programmet kan

- Køre flere agenter på samme pc. Hver agent har sit eget token og sin egen Windows-printer.
- Starte og stoppe alle agenter samlet. Fejler én agent, kører de øvrige videre.
- Vise kønavn og forbindelsesstatus, når agenten er logget på.
- Udskrive PDF i den størrelse og det antal kopier, jobbet angiver.
- Starte automatisk med Windows.
- Ligge i proceslinjen, når vinduet lukkes. Programmet afsluttes fra tray-menuen.
- Søge efter en nyere version og udskifte programfilerne uden at røre indstillingerne.

## Sådan kører du det

Pak zip-filen ud, så `autoprint.exe` og `pdfium.dll` ligger i samme mappe, og start `autoprint.exe`.

Der skal ikke installeres Rust eller andre udviklingsværktøjer. Windows 10 eller nyere er nok. Printeren skal være installeret i Windows.

`pdfium.dll` læser PDF-filen og tegner siderne, før Windows sender dem til printeren. Uden den fil kan programmet starte, men det kan ikke udskrive.

Indstillinger gemmes under `%AppData%\AutoPrint\AutoPrint\config.json`.

## Hent

Den seneste version ligger under [Releases](https://github.com/seierup/autoprint-releases/releases). Zip-filen indeholder `autoprint.exe` og `pdfium.dll`.