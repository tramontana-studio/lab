# heatmap

A live heat effect on a white page full of random words, 3 screens wide and 3 screens tall: where the pointer rests, a mark appears and grows.

Open `index.html` in a browser. No build step, no install.

## What it does

- **Mouse**: when the pointer rests (within 8 px) for 1 second, a small dot appears with a blurred halo around it. The longer the pointer stays, the stronger and larger the halo gets, for about 10 seconds. Moving or leaving the window ends the spot.
- **Touch**: touch and hold grows a spot for as long as the finger stays. On touch screens the halo starts bigger, so it shows around the fingertip, and grows faster and larger (full after 3 seconds). A quick tap leaves a small blue spot.
- **Trail**: spots stay. Each new spot is joined to the previous one by a thin line that draws itself in.
- **Look**: the halo reveals a radial gradient as it grows: a new spot is only light blue, then pink, orange and finally red appear at its centre as it grows. It is drawn with `mix-blend-mode: multiply` so the words stay readable through it. The centre dot and the line are black.
- **Navigation**: with a mouse there is no scrolling: the view follows the pointer (pointer at the left edge shows the far left of the page, at the bottom the bottom) and glides there. The wheel is off. On touch screens you drag to move around, and the view glides on with momentum after the finger lifts.
- **Delete heatmap**: a small pill at the bottom right, shown after the first dot, clears all spots.
- **Parallax**: the words move at different speeds, bigger words faster than small ones. Each spot is pinned to its nearest word, so the dots and lines move with the words.
- Off under `prefers-reduced-motion`.

Purely visual: nothing is recorded, stored or sent anywhere, and everything is gone when the page is left. The words are placed at random on every visit.

## Fonts

Tramontana Sans is embedded in the page. Geist Mono loads from Google Fonts.
