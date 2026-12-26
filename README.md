# Character Card Tools

![A workshop press making blank trading cards under a green lamp](images/card-press.jpg)

Small free tools to make, check and convert AI character cards.

**[Open the tools in your browser](https://pacslim.github.io/character-card-tools/)**

| Tool | What it does | Runs in |
|---|---|---|
| [Tavern Card Maker](https://pacslim.github.io/character-card-tools/tavern_card_maker.html) | Puts a character inside a picture. Opens existing cards and adds a lorebook | Browser |
| [Platform Converter](https://pacslim.github.io/character-card-tools/platform_converter.html) | Reworks one character for several chat platforms | Browser |
| `make_tavern_card.ps1` | Makes a card PNG from a JSON file | Windows PowerShell |
| `check_tavern_card.ps1` | Checks a card PNG for errors and prints what is in it | Windows PowerShell |
| `text_squeeze.py` | Shortens text that only an AI reads, to save tokens | Python 3 |

The browser tools upload nothing.

## Make a card from the example
```powershell
powershell -ExecutionPolicy Bypass -File make_tavern_card.ps1 -Card examples\lantern.json -Out out\lantern.png -Creator "Your name" -WithV3
```
```powershell
powershell -ExecutionPolicy Bypass -File check_tavern_card.ps1 out\lantern.png
```
An older card with the same name is kept as `*_previous`.

## Shorten a text
```
python text_squeeze.py notes.md -o notes_short.md
```
It leaves negations, numbers, conditions, `{{macros}}`, code and quoted text alone. It is a first pass and can drop small words such as "is", so read the result before you use it.

## And now, a word from our sponsor: us

[![Tavern Card Maker: a slime innkeeper with a candle in his mug, and a big playing card with a knight](https://pacslim.github.io/fellowship-of-the-slop-toolkit/images/ad-tavern-card.jpg)](https://pacslim.github.io/character-card-tools/tavern_card_maker.html)

*Hides a whole character inside one picture. The picture never tells.*

[![Platform Converter: a mechanic presses a button on a big green machine that smiles back](https://pacslim.github.io/fellowship-of-the-slop-toolkit/images/ad-converter.jpg)](https://pacslim.github.io/character-card-tools/platform_converter.html)

*Your character is moving house. We carry the boxes.*

More adverts, all for free things, are on [the toolkit of the Fellowship of the Slop](https://pacslim.github.io/fellowship-of-the-slop-toolkit/#ads).

## Licence
Use, change and share it, also commercially, as long as you keep the credit.

- **Code:** [MIT](LICENSE)
- **Texts and the Lantern example:** [CC BY 4.0](LICENSE-CC-BY). Credit: *Milscap, WSFM*

## Made by
Milscap ([@RecognizesReal](https://x.com/RecognizesReal)) of Weird Science 'N Freakin' Magick (WSFM), with AI help. Part of the free tools shared with [The Fellowship of the Slop](https://pacslim.github.io/fellowship-of-the-slop-toolkit/).
