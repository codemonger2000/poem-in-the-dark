# Poem in the dark

Write a poem on the note. Every line becomes a living 3D ASCII picture, drawn with the letters of that line.

Everything runs in the browser. There is no server and no AI model, and poems never leave the device.

- `index.html`: the whole site
- `vocab.json`: a word map that links words to pictures and moods

To run it on your computer: `python3 -m http.server`, then open http://localhost:8000

The word map was made with [wink-embeddings-sg-100d](https://github.com/winkjs/wink-embeddings-sg-100d) (MIT, based on GloVe) and [wordfreq](https://github.com/rspeer/wordfreq). The font is DM Mono, from Google Fonts.
