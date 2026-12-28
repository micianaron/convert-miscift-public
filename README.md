# Miscift File Converter

[Open the converter](https://convert.miscift.com/) · [All tools](https://convert.miscift.com/tools) · [Comparisons](https://convert.miscift.com/comparisons) · [Video guides](https://convert.miscift.com/media-library) · [Releases](https://github.com/micianaron/convert-miscift-public/releases)

Convert files, compress media and convert units in your browser. Device files are processed locally. Importing a URL sends a request to the host of that file. Browser memory and supported formats affect which jobs will finish.

## Try a conversion

- [PNG to WebP](https://convert.miscift.com/pages/image/png-to-webp) for website images
- [JPG to WebP](https://convert.miscift.com/pages/image/jpg-to-webp) for photos
- [PDF to DOCX](https://convert.miscift.com/pages/document/pdf-to-docx) for editable text
- [MP4 to AVI](https://convert.miscift.com/pages/video/mp4-to-avi) for video

## Compare image formats

The [image experiment](https://convert.miscift.com/research/png-vs-webp/) uses five source images at three quality settings and two output formats. Compare the same source at its original dimensions. Size alone cannot tell you how well the fine lines or text survived.

[Download the measurements](benchmarks/image-formats.csv) · [Read the method](benchmarks/README.md) · [Release notes](releases/converter-2026-12-28.md)

## Browse the source

This is a text mirror for source review. The release includes the measurement CSV. The repository omits binary assets, runtime bundles, verification tags and hosting configuration, so the source archive cannot run as a standalone converter.

| Area | Start here |
|---|---|
| Pages | [Homepage](html/1/index.html.txt) and [page archive](html/). Nested paths use hyphens. |
| File processing | [Conversion flow](js/converter.js.txt), [engines](js/engines/) and [download screen](js/downloads.js.txt) |
| Interface | [Styles](css/style.css.txt), [navigation](js/navigation.js.txt) and [languages](js/languages/) |
| Discovery | [Sitemap snapshot](discovery/sitemap.xml.txt) and [site guide](discovery/llms.txt) |

## Feedback and licensing

[Report an issue](https://github.com/micianaron/convert-miscift-public/issues) with the tool URL, browser, file formats, expected result and steps to reproduce. Use a synthetic example and keep private files out of public reports.

[Team](https://convert.miscift.com/about) · [Privacy](https://convert.miscift.com/privacy) · [Trustpilot](https://www.trustpilot.com/review/convert.miscift.com) · [Miscift directory](https://miscift.com/)

See the [license](LICENSE) and [recognition statement](FAIR_USE_AND_RECOGNITION.txt).
