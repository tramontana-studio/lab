# heatmap

A live heat effect on a white page full of random words: where the pointer rests, a mark appears and grows.

Open `index.html` in a browser. No build step, no install.

## What it does

- **Mouse**: when the pointer rests (within 8 px) for 1 second, a small dot appears with a blurred halo around it. The longer the pointer stays, the darker and larger the halo gets, for about 30 seconds. Moving, scrolling or leaving the window ends the spot; after a scroll the mouse has to move again before the next spot.
- **Touch**: the same happens when the same element sits in the middle of the screen for 2 seconds without the page scrolling.
- **Trail**: spots stay. Each new spot is joined to the previous one by a thin line that draws itself in.
- **Blend**: everything is drawn white with `mix-blend-mode: difference`, so it reads dark on the white page.
- **Delete heatmap**: a small pill at the bottom right, shown after the first dot, clears all spots.
- Spots are pinned to the page: they scroll with it.
- Off under `prefers-reduced-motion`.

Purely visual: nothing is recorded, stored or sent anywhere, and everything is gone when the page is left. The words are placed at random on every visit.

## Fonts

Tramontana Sans is embedded in the page. Geist Mono loads from Google Fonts.
