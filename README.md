# Lidl Dark Mode

Userscript, který přepne e‑shop Lidl (lidl.cz, lidl.sk) do tmavého režimu. Řídí se vzhledem systému: ve světlém režimu nedělá nic.

Lidl vlastní tmavý motiv nemá, takže skript převádí barvy stránky za běhu: světlá pozadí ztmaví, tmavý text zesvětlí a značkové barvy (žlutá, červená cena, modrá tlačítka) nechá být. Fotky produktů zůstávají beze změny. Skript nic neodesílá a nic neukládá.

![Detail produktu v tmavém režimu](screenshots/product-dark.jpg)

## Instalace

1. Nainstalujte si do prohlížeče správce userscriptů:
   - **Safari** (Mac, iPhone, iPad): [Userscripts](https://apps.apple.com/app/userscripts/id1463298887)
   - **Chrome, Edge, Brave, Firefox**: [Tampermonkey](https://www.tampermonkey.net/) nebo [Violentmonkey](https://violentmonkey.github.io/)
2. Otevřete skript a potvrďte instalaci:

   https://raw.githubusercontent.com/kasparek-net/lidl-dark-mode/main/lidl-dark.user.js

## Známá omezení

- Výběr prodejny v hlavičce je uzavřená komponenta, takže se invertuje jako celek.

## Licence

MIT
