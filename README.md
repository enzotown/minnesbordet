# Minnesbordet — vad fattas?

Ett litet minnesspel för barn 4–7 år, med Kotten vid bordet.

Kotten dukar ett bord med 3–6 saker (äpple, svamp, blåbär, grankotte, sten, blomma,
löv, ekollon). Barnet tittar, en filt prasslar in över bordet, och en sak försvinner.
När filten dras bort ligger en streckad fläck kvar där saken låg — barnet minns vilken
sak det var och lägger tillbaka den från brickan med tre kort.

Sex rundor (3 → 6 saker), en stjärna per rätt svar, sedan fest där alla åtta sakerna
ligger på bordet och kan flyttas fritt. Ingen förlust, inga minuspoäng, ingen tid.

## Filer

| fil | vad |
|---|---|
| `index.html` | sidan, canvas + script |
| `app.js` | hela spelet (ritning, minneslogik, pekdon, testkrok `window.__mb`) |
| `kotten.js` | maskoten (från `verktyg/kotten/`) |
| `sma-ljud.js` | tyst pet när en yta inte svarar med ljud |
| `ljud/roster.txt` | meningarna som spelas in |
| `ljud/lines.js` | mening → mp3 (genererad av `verktyg/rost.py`) |
| `sw.js` | offline-cache (`kotten-minnesbordet-v1`) |
| `larare.html` | lärarsida med Lgr22-koppling |

## Testkrok

```js
__mb.start()      // börja spelet
__mb.snabb()      // hoppa över "titta"-fasen
__mb.state()      // fas, runda, borta-typ, bricka, stjärnor, alla sakers position
__mb.bricka()     // korten med x/y/r
__mb.tillTom(i)   // lägg bricka i på den tomma fläcken
__mb.fest()       // hoppa till festen
```

## Det här tränar spelet

Arbetsminne: hålla kvar en bild medan skärmen förändras, och sedan plocka fram den
ur minnet när frågan ställs. Klassikern "vad fattas?" på en bricka, gjord som en lek
med filt. Innehållet (meningar, beröm, festtext) är AI-skrivet när spelet byggdes och
ligger som data i `app.js`; inga AI-anrop sker när barnet spelar.