# Media and font notices

- Photographs in `photos/` are from Unsplash (https://unsplash.com/license),
  fetched at build-setup time from the documented photo IDs and served
  locally. The Dawn hero (`lake.jpg`) is the sourced alternate view
  recorded for this task; `woods.jpg` is used for “Walking the Dolomites”.
- Typefaces (Inter, Literata, Sora, Figtree) are the OFL-licensed
  Fontsource variable packages named in `package.json`; their OFL texts
  ship inside those packages under `node_modules` at build time and the
  compiled fonts are bundled into the static export.
- `icons/google-drive.svg`: “Google Drive” mark via gilbarbara/logos
  (CC0-1.0, see `icons-credits.json` in this folder). Google Drive is a
  trademark of Google; the mark labels the Google Drive sync row.
- `acorn.png` is the project acorn artwork from the transparent full-size brand master.
- Android navigation and format glyphs in `lib/icons.ts` are vector
  path data carried over from the archived design references.
- The Alpine background was generated for Save Offline. The tour uses a fictional
  library captured on an isolated Android emulator and in the interactive phone.
  Reader, translation and playback examples pair the current phone controls
  with captured Android content. The sharing example pairs the current article with the Android share sheet.
- Lucide icons are distributed under the terms in Lucide.txt.
- The opening book's lettering and ornament adapt the 1909 binding of
  Jack London's _Martin Eden_ (public domain in the United States).
  [Cover scan on Wikimedia Commons](<https://commons.wikimedia.org/wiki/File:Martin_Eden_(1909)_front_cover.png>).
- Phone controls in `components/pocket/PhoneIcon.tsx` and `FilterGlyph.tsx` use AndroidX Compose
  Material Icons 1.7.8 (Google and Android Open Source Project contributors,
  Apache 2.0, see Apache-2.0.txt). Converted to SVG paths, including the
  Android app’s combined 15-second skip icons. The filled globe and tag pair
  use the app’s own vector drawables.
- The phone Reader uses the Android app’s Atkinson Hyperlegible and OpenDyslexic
  regular fonts. See AtkinsonHyperlegible-OFL.txt and OpenDyslexic-OFL.txt.
