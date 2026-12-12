# Var är Kotten? – över, under, bakom

Var är Kotten? – över, under, bakom is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://varkotten.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/varkotten

> Kotten gömmer sig! Hitta Kotten på, under, bakom, bredvid och mellan – och lägg själv bollen där Kotten säger. Lägesord för förskolan, allt läses upp.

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

Kotten gömmer sig! Hitta Kotten på, under, bakom, bredvid och mellan – och lägg själv bollen där Kotten säger. Lägesord för förskolan, allt läses upp.

![Var är Kotten? – över, under, bakom](https://www.skolappar.org/images/5b30a2f384363503f4cc6bd35669efe7.png)

**Spela:** https://varkotten.skolappar.org · **På Skolappar:** [skolappar.org/app/varkotten](https://www.skolappar.org/app/varkotten) · öppen källkod (MIT)

## Om appen

Kotten gömmer sig vid ett bord, en låda, ett träd, en säng och en bil. Barnet hör ”Tryck på bilden där Kotten är under bordet” och trycker på rätt bild. Sedan är det barnets tur: ”Lägg bollen i lådan!” – dra bollen dit eller tryck på platsen. En runda är fem uppgifter, och valen blir fler i takt med att det går bra, med mellan och ibland en kluring om höger och vänster. Inget kräver läsning: allt läses upp. Fel kostar ingenting – barnet får en ledtråd och efter två försök visar Kotten svaret.

## Läroplanen

Var är Kotten? är gjord för förskolan och utgår från förskolans läroplan, Lpfö 18.

Förskolan's curriculum has no centralt innehåll, so `curriculum.json` is `[]`. The app supports the goal that
each child develops *sin förmåga att urskilja, uttrycka, undersöka och använda matematiska begrepp och samband
mellan begrepp* – here **läge, riktning och rum**: på, under, över, i, bakom, framför, bredvid, mellan, and
höger/vänster as a gentle Kluring for the oldest. Listening to and acting on spoken instructions also supports
the goal on understanding spoken language.

## Om Skolappar

Var är Kotten? är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lpfö 18 för förskolan, Lgr22 för grundskolan), är gratis att använda och är öppen källkod. Var är Kotten? körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## How it plays

- A round is 5 tasks: three **"Tryck på bilden där Kotten är under bordet"** (tap the right picture among
  2–4), then two **"Lägg bollen i lådan!"** (drag the ball – or tap a place – among 2–4 marked places).
- Level 1: two choices · level 2: three · level 3: four, with *mellan* and sometimes a Kluring
  (till höger / till vänster om trädet, two pictures, an arrow as the hint). Four or five right on the first try
  moves a level up; two or fewer moves one down. The level is kept on the device.
- A wrong try: a soft sound, the picture wiggles and a spoken hint explains the word ("Nästan! Under – det är
  längre ner, nedanför."). After two tries Kotten shows the answer (a pulsing ring) and the child taps it.
- The end of a round: Kotten cheers, stars, "Bra jobbat! Vill du spela en gång till?", one big ↻ button.
- Nothing needs reading: every question, hint and praise is a recorded line; 🔈 repeats the question.
  Text on screen is for the adult. 🔊 turns all sound off.

## Files

- `tasks.js` – the content: the scenes (drawn here as SVG, with back and front layers so Kotten can be *in*
  or *behind* something), the places in each, and `makeTask(level, index)`.
- `app.js` – the starter's engine, extended with picture cards, the ball drag and spoken feedback in sequence.
- `bilder/kotten/` – Skolappar's official Kotten pictures (skolappar.org/kotten/), not redrawn.
- `ljud/` – 47 recorded lines (Shipholm `speak`, voice `omni`), texts in `ljud/lines.json`. No speechSynthesis.

Play data goes to Skolappar's snippet when it is loaded: `round_start`, `level`, `hint`, `round_done` (percent
on the first try), `sound_off`. Nothing else leaves the device.

Voice: OmniVoice (k2-fsa, CC BY-NC); the full attribution is in the app's "För vuxna".

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
