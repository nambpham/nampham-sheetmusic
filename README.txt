NAM PHAM INTERACTIVE SHEET MUSIC — prototype v1.0

Windows local test: extract ZIP, open Command Prompt in extracted folder,
run: py -m http.server 8000
Open http://localhost:8000/?song=mua-dem-doc-hanh in Chrome or Edge.
Internet is needed for the pinned OSMD CDN library. Do not double-click index.html.

GitHub Pages: create a repository, upload the contents of this folder (not the
outer folder), then Settings > Pages > Deploy from a branch > main / root.
Use the published Pages address followed by /?song=mua-dem-doc-hanh as the
link in Google Sites. Test on iPad Safari. A custom subdomain is optional.
Only publish scores and PDFs you have rights to distribute; public files can
be downloaded. The supplied score credits Duy Hải.

Add songs: put MusicXML and optional PDF in scores/ and add a unique entry
in catalog.json following the existing example. This prototype expects a PDF
path and a key label (e.g. Am). It supports single-key lead sheets; verify
modulations, enharmonic spelling, slash chords, lyrics and print layout.
The key selector uses the nearest octave (minus 6 through plus 5 semitones).
Performance mode hides site chrome; it is not OS-level fullscreen.
Playback, offline caching and transposed MusicXML download are not included.
Browser printing is available; exact one-page MuseScore layout is not assured.
The prototype has not been run in a browser in this environment.
