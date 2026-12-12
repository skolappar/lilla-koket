# Kotten lagar mat

Kotten lagar mat is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://lilla-koket.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.

> Följ ett bildrecept steg för steg – tvätta händerna, skär, stek och servera – och skriv sedan receptet själv.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Ett bildrecept för förskoleklass–åk 2: följ receptet steg för steg och skriv sedan receptet själv.
Kotten guidar med inspelad röst. Del av [skolappar.org](https://www.skolappar.org/app/lilla-koket).

**Lgr22:** HKK.1-6.1.3 (enkla recept, läsa och följa), HKK.1-6.1.6 (hygien),
MA.1-3.2.4 (entydiga stegvisa instruktioner).

## Fyra nivåer
1. **Följ receptet** – nästa steg lyser; dra saken till rätt plats.
2. **Läs receptet** – inget lyser; barnet läser kortet själv.
3. **Kom ihåg** – kortet vänds; Kotten visar det igen efter två miss.
4. **Skriv receptet** – lägg stegkorten i rätt ordning och tryck Laga.

Sju rätter (tomatmacka, morotsstavar, stekt ägg, bullar, fruktsallad, äggröra, pannkakor),
fyra per runda. Alla börjar med att tvätta händerna.

## Filer
- `index.html`, `style.css`, `app.js` – appen, inga beroenden
- `recept.js` – platser, saker, recept, nivåer och repliker
- `bilder/` – bilder ritade med Shipholms `draw`; `kotten/` – Kottens officiella figurer
- `ljud/` – repliker inspelade med OmniVoice (CC BY-NC); `ljud/lines.json` id → text
- `verify.cjs` – spelar alla nivåer i Playwright (`node verify.cjs`, server på port 8765)

Statisk sajt, byggs av Shipholm från `Dockerfile` (nginx).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
