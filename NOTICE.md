# Source and licensing notice

The source PDF stored at `data/n2878-CJKComponents.pdf` is an unchanged copy
of:

- IRG N2878, *Updated proposal to encode CJK Unified Ideographs Components*
- <https://www.unicode.org/irg/docs/n2878-CJKComponents4IDS.pdf>
- Document date: 2025-10-09
- Retrieved: 2026-08-07
- Source PDF SHA-256:
  `089a50e6b022ec54acea36c392ef9f05e6ad09b991a0bd42986f34f26cfb3cb1`

The eleven packaged metadata files are extracted unchanged. The packaged
TrueType font is a generated derivative of the PDF attachment
`CJKComp-Regular.ttf`. `_generate.ts` adds the `irg-n2878-` filename prefix
and rewrites the OpenType family, full, preferred-family, unique, and
PostScript name records to identify IRG N2878. The generated font checksum
therefore differs from the attachment checksum.

The generator validates the source PDF checksum, all twelve attachment
checksums, and the exact attachment set. It also verifies that every non-name
font table remains byte-for-byte unchanged, apart from the required
`head.checkSumAdjustment`, and separately checks that the glyph count and
Unicode cmap do not change.

The source proposal does not state a public redistribution license for the
font. The source font has no copyright or license entry in its OpenType name
table.

The Unicode Terms of Use prohibit copying, extracting, or publicly
redistributing fonts from Unicode products unless a broader permission or
license applies:

<https://www.unicode.org/copyright.html>

For that reason this package is marked `private` and `UNLICENSED`. It is
intended only to organize a local copy obtained from the official proposal.
Do not publish or redistribute this package until the relevant font owners or
proposal submitters provide permission that covers standalone redistribution.

No ownership of the font or glyph designs is claimed by this package's
maintainer. The package metadata, stylesheet, and documentation do not add a
license to the underlying font.
