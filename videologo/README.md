# videologo

A single-page tool that overlays the animated **tramontana** wordmark and a weather line on a video and exports a 1080 × 1920 (9:16) clip.

Open `index.html` in Chrome. No build step, no install.

## What it does

- **Video**: load any video (drag and drop or button). It is cropped to 9:16 from the centre. Brightness and contrast can be adjusted.
- **Logo**: the letters of "tramontana" spread and close with the wind, using the same logic as the wordmark on the website. Gusts set how far they open, wind speed sets how fast they move.
- **Weather line**: date (dd.mm.yyyy), time (CET/CEST), temperature, a wind arrow and the wind speed. By default it is exactly as wide as the logo container and sits below it. Logo and weather line are centred as one block.
- **Coordinates**: locked at the bottom (164 px from the bottom edge), left-aligned with the logo in its default centred position and set in the same font and size as the weather data. They cannot be moved and never follow the block.
- **Coordinate field**: read from the video metadata when present (iPhone/QuickTime location, or ©xyz from Android, GoPro, DJI) and shown in an editable field. Accepts `45.46, 9.19`, `45.46° N, 9.19° E`, decimal commas. The coordinates text on the video and the Open-Meteo weather lookup both use it. Without GPS in the video, the default is 38.0171° N, 12.5074° E.
- **Layout**: logo and weather line always move and resize together as one block. Drag it on the preview, resize it with the corner square or the slider. While dragging, 1 px dotted magenta smart guides appear and snap to the frame's centre and edges and to the coordinates' height.
- **Data**:
  - *Live*: current Trapani conditions from [Open-Meteo](https://open-meteo.com), refreshed every 5 minutes.
  - *From the video*: when you load a video, its recording date and time are read from the file's metadata (QuickTime/iPhone creation date with time zone, otherwise the MP4 creation time). The tool switches to *Data e ora*, fills them in and fetches the wind for that moment. Everything stays editable, and a button restores the video's date after you edit it.
  - *Data e ora*: pick any date and time and type speed, gusts, direction and temperature yourself, or press "Recupera il vento di quel momento" to fetch the hourly Open-Meteo values for that moment (weather models for roughly the last 80 days and the next 16; ERA5 archive back to 1940).
- **Sky gradient**: on loading, the tool samples 7 moments of the video (the first 10 s) and finds the sky as the smooth area connected to the top edge, so buildings, trees, mountains and sea are left out. It averages only those sky pixels row by row, stops at the horizon, and builds a 4-colour vertical gradient from the top of the sky to the horizon. Tap a colour square to correct any of the four. A *Video / Gradiente* switch shows either background in the preview; brightness and contrast apply to both.
- **Export**: one file only, for the background chosen with the *Video / Gradiente* switch, recorded in real time with `MediaRecorder` (MP4 where the browser supports it, otherwise WebM). *Video*: the video with its audio, at most 10 s. *Gradiente*: the sky gradient, always 5 s, no audio, with the logo starting where it would have ended after the video (so the two can be joined as one animation). On a phone or tablet the file goes to the share sheet via a *Salva nel rullino* button (then *Salva video* puts it in the camera roll); on a computer it downloads. The record button and progress bar are yellow while recording and green when done.

Layout and data choices are remembered in the browser's local storage.

## Fonts

Tramontana Sans is embedded in the page. Geist Mono loads from Google Fonts.
