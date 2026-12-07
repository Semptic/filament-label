# filament-label

Make a spool label in your browser: type the filament details, preview the
raised text in 3D, and download a ready-to-slice 3MF.

**Try it: <https://label.print.kuhn.cloud>**

## How it works

The tab is generated in the page, nothing to download first:

1. Fill in the label text: Type, Color and Brand.
2. Adjust text height and size, pick single colour, two colours with a manual
   change, or two colours on a Prusa INDX / MMU3, and check the 3D preview.
3. Click **Download 3MF**.
4. Open it in PrusaSlicer as a project (**File → Open Project**, or “Open as project” in the dialog).
   Importing only the 3D models drops the manual colour change.

The tab is 60 × 82 × 3.2 mm. It has a label plate, a hook plate with a slot for the box lid (4.6 mm
entrance, then 3.8 mm at mid-thickness with chamfers to 8.2 mm on both faces),
and a print-in-place double hinge between them (round 45° cones from the pocket walls of
each plate, two solid links with a conical socket at each end). The 3MF is a PrusaSlicer project with one
object whose parts are the label, hook, links and text, so the text can get its own filament
or a colour change. It also sets 15 % gyroid infill for the tab and 30 % grid for the hinge links, and prints the text slowly (30 mm/s outlines, 40 mm/s otherwise) so the small
letters come out clean; the rest comes from your print profile.
Text is set in Arimo Bold; the color line is a bit smaller than the type, and the brand smaller still. The design is not yet test-printed.

## Privacy

Everything runs client-side. Your text stays in the browser, and the
colour choice is remembered in its local storage. The
page only fetches its libraries (three.js, JSZip, opentype.js) and the Arimo
font from public CDNs.

## Run locally

It is a single static file: open `index.html`, or serve the folder with any
web server, for example `python3 -m http.server`.

## Releases and deployment

Publishing a GitHub release runs `.github/workflows/release.yml`, which attaches
`index.html` and `index.html.sha256` to it. The infrastructure repo downloads
that asset for a pinned version and verifies the checksum, so a release only
goes live at label.print.kuhn.cloud when the pin is bumped.

```bash
gh release create v0.1.2 --generate-notes
```

## License

[MIT](LICENSE).
