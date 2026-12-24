# Aruba Webstudio: design

Updated 18 Dec 2026. Replaces the navy-and-limestone palette of 5 Nov. This file is the direction brief and the
design record in one; change it when the site changes.

## Job of the page
Get a WhatsApp message from an Aruban business owner ("what we sell, what a customer should do") after they have
seen work they can open and prices they can read. Phone first, often from a WhatsApp link, outdoors.

## Direction: the survey sheet
The studio reads the island the way a surveyor does: contour lines from the real elevation model, named summits
(Hooiberg 165, Jamanota 188), Oranjestad pinned, and the trade wind measured, not described. The page looks like a
printed topographic sheet: olive ink on yellow paper, a grey grid, red only for live marks.

World it comes from: survey sheets, trig points, contour lines, the trade wind, divi-divi trees bent west, limestone,
WhatsApp, the Kadaster map, field notebooks, Oranjestad.

References and what we take:
- Swiss and Dutch topographic sheets (swisstopo, Kadaster): ink on tinted paper, labels that sit on a plate of the page colour.
- Sanzo Wada, A Dictionary of Color Combinations, no. 303: the whole palette.
- Teenage Engineering product pages: one dark key, square-cut, labels in mono.

## Colour: Wada combination 303
| Role | Day | Night |
|---|---|---|
| Ground | #FCF3D6 (Naples tinted), hero #FBE6A0 Naples Yellow | #253122 Deep Slate Olive |
| Ink | #253122 Deep Slate Olive (12.3:1) | #FBE6A0 Naples Yellow (11:1) |
| Muted text | #4F5A47 (6.6:1) | #B6BFC1 Neutral Gray (7.3:1) |
| Fine print | #5E6854 (5.3:1) | #9AA39A (5.2:1) |
| Rules, grid | #B6BFC1 Neutral Gray | #3C4A38 |
| Key (button) | olive on Naples text | Naples with olive text |
| Live mark | #F15A30 Peach Red | #F15A30 Peach Red |

Peach Red is never text and never a fill at rest. It marks what is live or touched: the wind arrow, the Oranjestad
pin, the button under a finger, the land's glow under a finger, text selection. On Naples it is 2.7:1, so it always
sits beside words that carry the meaning.

Night follows the phone (`prefers-color-scheme`); the unthemed `:root` is night, the light block is day.

## Type
- Familjen Grotesk 400-600 (OFL, self-hosted, Latin-1 subset): headlines and body. Tight tracking on display sizes.
- Martian Mono 400: survey notes only (captions, map labels, the wind, step timings, the hero note).
- No third face. No italic accents in headlines.

## Shape and depth
Square-cut: 2px radius on the button, photos and the skip link. Phone screenshots keep their phone corner.
Depth from one soft shadow on screenshots only. Hairline rules in Neutral Gray between rows.

## Signature move: the live trade wind (WILD-IDEAS no. 2)
On load (after first paint) the page asks Open-Meteo for the wind over Oranjestad this hour (free, no key, no cookie,
credited in the footer). The hero's contour land turns to drift downwind at a speed scaled from it (25 km/h = the old
fixed speed), easing over a few seconds, and a mono note with a red arrow states the reading. No reading = no note and
the default drift; nothing is ever invented. Reduced motion: the still frame, note still shown.
The land also answers touch (lift and ripple under a finger). That stays; it is the same land.

## Motion
ease-out cubic-bezier(.22,1,.36,1); 160 ms for presses, 300 ms for the sticky key, 900 ms for the land fading in.
No scroll reveals, no hover lift, no bounce.

## Not doing
Pill buttons, purple or blue gradients, glass, emoji icons, 01/02/03 markers (steps carry their timing instead),
a grey lede under every headline, stock or generated photos (all photos are the clients' own or real screenshots),
invented numbers.

## Kept from before (still true)
Visitor counter `<img src="https://system.arubawebstudio.com/px?s=aws">` at the end of body; `check.py` fails without it.
`check.py` is the one check; run it against any deployment URL before and after a deploy.

## Front desk block (24 Dec 2026)
Between the hero and the work: what the front desk does, US$49 a month, "Try our front desk" and the offer page. The picture is our
own desk. Languages and price must be the ones /frontdesk/ says; `check.py` compares them.

## Open
`brand/` (the brand book page and `brand/tokens.css`) still shows the 5 Nov navy palette. Move it to 303 next.
