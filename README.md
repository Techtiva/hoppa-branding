# Exempelkommun – exempel på varumärke för Hoppa

Exempelkommun är påhittad. Mappen visar hur en kommun eller annan organisation
ger Hoppa sitt eget namn, sina färger och sin logotyp. Kopiera den och byt ut
innehållet.

- `brand.json` – namn, färger (grönt och vitt), organisation och svenska som standardspråk
- `logo.svg` – produktens symbol, även ikon för agenten
- `org-logo.svg` – organisationens logotyp, visas bredvid produktens
- `favicon.ico` – ikon i webbläsarens flik

## Använda mappen

**Servern:** låt `BRAND_PATH` i `.env` peka på mappen och starta om. Alla fält
beskrivs i `docs/branding.md` i serverns repo.

**Agenten:** bygg från agentens repo och ange sökvägen till mappen:

    .\scripts\build.ps1 -Brand ..\min-kommun

## Innan ni installerar agenten

- Skapa ett eget `upgradeCode` med `[guid]::NewGuid()` i PowerShell. Två
  organisationer ska aldrig använda samma.
- Välj `serviceName`, `dirName`, `agentExe` och `appExe` en gång för alla. Om de
  eller `upgradeCode` ändras senare kan nya versioner inte uppgradera
  installerade agenter.
- Lägg inte upp kommunvapen eller andra skyddade logotyper publikt. Ha den egna
  mappen i ett privat repo.
