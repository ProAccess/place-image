# Enhanced image and caption control for Markdown

The *place-image.lua* Pandoc filter addresses commonly encountered
shortcomings when displaying images and captions in documents created by
Pandoc from markdown documents. You can specify image and caption
parameters directly within markdown image statements. The examples below
illustrate the results; substitute your own images when trying them.

<a id="fig_1"></a><p align="left"><img src="./images-md/1-px.png" width="5.0%" height="0.0px" align="left"><img src="./images-md/1-px.png" width="5.0%" height="0.0px" align="right"><span style='font-family:; font-style:plain; font-size:medium; '><span style='font-style:normal; font-weight:normal; '></span></span></p><p align="center"><img src="./images-md/examples.png" width="100.0%"></p>

# What’s new in the 2026 filter

The 2026 version preserves the original image/caption placement
capabilities and adds several practical enhancements for SVG workflows,
theming, and metadata handling.

Existing image/caption syntax remains familiar. The December update also
changes the default PDF layout for eligible text-wrapped images; see
[Coordinated PDF layout](#coordinated-pdf-layout) before migrating a
document with manual wrap adjustments.

## New highlights

-   SVG-specific styling directives: `fill`, `stroke_color`, and
    `stroke_width`.
-   New `height` parameter for images, with automatic height derivation
    from width when omitted.
-   Accent theming via YAML (`accent_color` or `accent_palette`) for
    consistent SVG color tokens.
-   More robust `imageplacement` YAML parsing, including key/value
    object format.
-   Inline icon mode via image class `.inline-icon`.
-   Improved debug control via metadata (`debug`, `verbose`),
    environment (`DEBUG`, `VERBOSE`), and Pandoc verbosity.
-   Coordinated PDF layout that measures images and captions, reserves
    room for preceding headings, and closes wraps before incompatible
    blocks.
-   Native image identifiers for cross-references, including unique Word
    bookmark identifiers.
-   SVG-to-PNG conversion for PDF even when no recoloring is requested,
    and content-sensitive generated filenames.
-   Recovery from unambiguous filename-case differences where
    directory-listing support is available.
-   Preserved fenced code blocks and optional flowing inline code for
    PDF/LaTeX.

The net effect: less repetitive hand-tuning, easier color consistency,
and fewer “why is this one image being weird?” episodes.

## Quick examples for the new features

The snippets below are intended to be copy/paste-friendly so you can
test each feature quickly in your own document.

``` markdown
![County map](./images-md/county-map.svg){width=48% fill=#1e3a5f}
```

``` markdown
![Boundary](./images-md/boundary.svg){width=52% fill=accent-light stroke_color=accent-dark stroke_width=1.2}
```

``` markdown
Board vote ![](./images-md/check.svg){.inline-icon width=0.18in fill=accent-dark} passed unanimously.
```

``` yaml
accent_color: "#1e3a5f"
```

or

``` yaml
accent_palette:
  accent: "#1e3a5f"
  accent-medium: "#2b527f"
  accent-light: "#4f7399"
  accent-lighter: "#7390b0"
  accent-dark: "#17304e"
  accent-darker: "#12263f"
```

## Linking to an image

Give an image a unique Pandoc identifier, then link to it from the
document:

``` markdown
See the [elections packet](#elections-packet).

![Elections packet](./images-md/elections.jpg){#elections-packet width=75%}
```

Native identifiers are preferred over the older `label{name}` notation
embedded in captions. The filter uses the identifier for image targets,
including Word bookmarks and Markdown/GFM anchors.

## SVG colors and conversion

An explicit `accent_palette` can override selected shades; unspecified
shades are derived from its `accent` color, or from `accent_color` when
no palette base is supplied. Supported shade names include
`accent-medium`, `accent-light`, `accent-lighter`, `accent-lightest`,
`accent-dark`, `accent-darker`, and `accent-darkest`.

For `fill`, use a supported accent token or a three- or six-digit hex
color. Invalid fill colors produce an error rather than silently using
the base accent. A fill-only recoloring tints the artwork while
retaining transparency; adding `stroke_color` uses the filter’s
fill/stroke styling path.

For PDF/LaTeX, SVG images are converted to PNG, whether or not a `fill`
option is present. Install `rsvg-convert` (librsvg), or ImageMagick’s
`convert` as a fallback. Conversion failure is reported explicitly.
Generated filenames include source content where applicable so that
editing an SVG does not reuse an obsolete conversion.

Use the exact spelling and letter case of image filenames. When an exact
local path cannot be found, the filter can recover a uniquely matching
case variant and writes a diagnostic note. This fallback requires
Pandoc’s directory-listing API; ambiguous matches are not guessed.

# Document formats supported

It is assumed you already have installed Pandoc. If not, information is
provided [here](https://pandoc.org/installing.html).

Currently this filter supports Pandoc conversion of markdown documents
to

-   html — For web
-   docx — For MS Word documents
-   pdf — For convenient document exchange. If you intend to create pdf
    or LaTeX documents, you will need to have *LaTeX* installed. Click
    [here](https://www.latex-project.org/get/) for more information. The
    ‘[wrapfig](https://www.ctan.org/pkg/wrapfig?lang=en)’ package is
    required for text-wrap. (For using with PDF/LaTeX docs, see
    *[Special considerations for floated images in latex/pdf
    documents](#using-wrapfig)*, below.)
-   latex — For typesetting and pdf conversion.
-   epub — For commonly available e-published format
-   gfm — For creating Github-flavored markdown `.md` files (limited
    support). Although Github filters out most attributes, this filter
    does provide limited capability for sizing and positioning graphics
    and captions to left, right and center. If you are viewing this via
    a github Readme.md file, it was created with Pandoc using this
    place-image lua filter.

### Example file included

The master document used to create this *gfm* markdown readme.md is
named **README-master.Rmd**. (Although it is in the *R* flavor of
markdown, it is substantially identical to a *.md* format.) It is
included in the github repository so you can view how the YAML headers
are set up for the various output formats and how both global and
individual image parameters are set.

# Parameters you can control

The place-image filter allows you to specify any of these parameters:

## For images and captions

-   width – Image width, e.g., `width=40%`
-   height – Image height. If omitted, the filter may auto-derive it
    from width and intrinsic ratio.
-   position – Horizontal position on page (`left`, `center`, `right`,
    `float-left`, `float-right`). For example, `position=float-right`
    Floats are text-wrapped.)
-   h_padding, v_padding – Padding between image, caption and
    surrounding text, e.g., `v_padding=15px`
-   fill – (SVG only) Recolors SVG fill. Can be hex (e.g.,
    `fill=#1e3a5f`) or accent token (e.g., `fill=accent-dark`).
-   stroke_color – (SVG only) Recolors SVG stroke. Can be hex or accent
    token.
-   stroke_width – (SVG only) Overrides SVG stroke width.
-   cap_width – Width of caption text. If expressed as percent, will be
    relative to image width, e.g., `cap_width=95%`
-   cap_space – Space between caption and image, e.g., `cap_space=10px`
-   cap_position – Vertical position relative to image: `above` or
    `below`. Default is `above`. `cap_position=above`
-   cap_h\_position – horizontal position of caption block relative to
    image (`left`, `center`, `right`). For example,
    `cap_h_position=right` Default is `center`.
-   cap_text_align – If specified: `left`, `center`, `right`,
    e.g. `cap_text_align=center`
-   cap_text_size – If specified: `small`, `normal`, `large`. Default is
    normal. For example, `cap_text_size=small`.
-   cap_text_font – If specified, font must be among system fonts.
-   cap_text_style – If specified: `plain`, `italic`, `bold`,
    `bold-oblique`, `bold-italic`. Default is `plain`.
-   cap_label – If specified, can be any, e.g., “Figure”, “Photo”, “My
    Fantastic Table”, etc. Number following label will be respective to
    the label.
-   cap_label_style – If specified: `plain`, `italic`, `bold`,
    ``` bold-oblique``, bold-italic ```. Default is `plain`.
-   cap_label_sep – If specified, indicates separator between caption
    label number and caption. A space character should be represented by
    an underscore character (“`_`”). For example, for a label like
    `"Figure 2: My caption"` you would indicate the separator as `":_"`.
-   md_cap_ht_adj – (Markdown/gfm documents only) — Allows tweaking the
    height of the vertical caption container, should you find a caption
    failing to be contained properly, e.g., `md_cap_ht_adj=4`.

The following legacy controls apply to PDF/LaTeX images outside the
coordinated layout described below. They do not control managed images
in coordinated mode.

-   close_frame – Inserts stretchable vertical space after a legacy
    image, e.g. `close_frame=true`. It is not a reliable wrap-reset
    command and can create large gaps.
-   adjust_frame_ht – Adjusts the estimated wrap-line count by an
    integer from -99 through 99, e.g. `adjust_frame_ht=-2`. When no
    baseline can be estimated, the supplied value is used directly.
-   pdf_anchor_strict – Selects strict versus movable legacy float
    anchoring, e.g. `pdf_anchor_strict=true`.

## For headings

The standalone filter does not implement a general `keep_with_next`
heading parameter. Coordinated PDF layout automatically reserves space
for consecutive headings immediately preceding a managed image. The HOA
application additionally uses a separate `sectionator.lua` filter for
heading options; those options are not supplied by this repository.

## Control globally or just individually

This filter lets you specify display of images in two ways: (1) for each
image and (2) for all images, globally.

### You can specify params for each [specific image](#image_specific)

Each markdown image statement can include desired parameters, which will
override any default or global parameters. For example, you can specify
an image width, its caption label and caption position like this:

`![My caption](my-image.jpg){width=2.5in cap_label="My Figure" cap_position=above}`

### … or globally, for *all* images

You can affect all images within a global
“[imageplacement](#global-params)” statement in the YAML Meta section at
the top of the markdown document, e.g.,

`imageplacement: width=45%, cap_label="My Figure", cap_position=above`

In the 2026 filter, you may also use YAML object form, which is often
easier to maintain:

``` yaml
imageplacement:
  width: 45%
  position: float-right
  cap_label: Figure
  cap_label_sep: ":_"
  pdf.width: 38%
```

This object form is usually easier to read and edit than long
comma-separated strings, especially once you add multiple
format-specific overrides.

### You can even specify different image params for different document types

You can preface any parameter with a document format identifier and that
parameter will override any default or other image parameter for that
document type. For example, the following will set the image width at
50% of page width for any supported format except pdf and docx images,
which will be sized separately:

`![My caption](my-image.jpg){position=float-right width=50% pdf.width=40% docx.width=45%}`

Supported document format identifiers include the following:

-   html. — For web
-   docx. — For MS Word documents
-   pdf. — For convenient document exchange
-   latex. — For typesetting and pdf conversion
-   epub. — For commonly available e-published format
-   gfm. — For creating Github-flavored markdown `.md` files (limited
    support)

<a name="image_specific"></a>

## Parameters for a specific image

Parameters in *specific image* statements must *not* be separated by
commas; doing so will cause Pandoc to throw up in its mouth, with
unexpected results. (This contrasts with how global parameters must be
separated *with* commas within the YAML Meta statement. I know, I know —
but that’s out of my control.)

The following illustrates how to easily size a specific image to 45% of
page width, float it to the right with text wrapped around it, and place
the caption *below* (rather than above) the image.

`![My caption](my-image.jpg){width=45% position=float-right cap_position=below}`

These and other available parameters are [listed
below](#commands-table).

<a name="global-params"></a>

## Global parameters applying to *all* doc images

Note, global parameters must be separated *with* commas within the
global YAML Meta imageplacement statement at the top of the markdown
document, for example,

`imageplacement: cap_label="Figure", cap_label_sep=":_"`

Global parameter(s) apply to *all* images or any parameter not otherwise
specified in a specific image statement. For example, you may wish to
include a standard label for all images, such as “My Figure 1:” to
precede each image caption. You can accomplish this with this
‘imageplacement’ statement in your YAML header:

<pre><code>
---
title: "Plan for Controlling Weather"
<span style="color:#45c">imageplacement: cap_label="My Figure", cap_label_sep=":_"</span>
output:
  html_document:
    pandoc_args: ["--lua-filter=place-image.lua"]
    css: "css-md/mdstyles.css"
    template: "templates/default.html5"
params:
  author: Your Name
---
</code></pre>

This will cause every image to be preceded by the label “My Figure”
followed by a space and sequence number particular to the label. The
parameter line

`cap_label_sep=":_"`

will cause a colon and space to separate that from the caption, as in
“My Figure 3: This is my caption…”

You can cause the label to be bold face by adding the “cap_label_style”
parameter, for example,

`imageplacement: cap_label="My Figure", cap_label_sep=":_", cap_label_style=bold`

This would produce a caption like this: “**My Figure 3:** This is my
caption…”

> Note 1 — If you use legacy one-line `imageplacement` string syntax,
> parameters should be separated by commas. In the 2026 filter, YAML
> object form is also supported and is generally the safer,
> easier-to-maintain approach.

> Note 2 — Note the “cap_label_sep” parameter of “:\_”. The underscore
> character following the colon indicates a space “ ” character. This is
> because an actual space character in a YAML parameter string also can
> cause a “scan” error. Therefore, use the “\_” underscore character to
> indicate a space.

<a name="commands-table"></a>

# Image parameter details

Below is a table of parameters you can include. Wherever a size
dimension is required, the number must be followed immediately by one of
“%”, “in”, “cm”, “mm” or “px”. (Ensure there are no spaces between the
number and dimension, e.g., “350px”. “350 px” may produce unexpected
results.)

-   % — percentage of parent width
-   in — inches
-   cm — centimeters
-   mm — millimeters
-   px — pixels (at 96 per-inch)

Parameters appear between curly brackets (‘{ }’) immediately after a
markdown element; they may be placed in any order, separated by a space.
For example:

`![My caption](my-image.jpg){position=float-left cap_position=below width=50%}`
 

## Parameters you can use

### For images and captions

| Parameter         | Notes                                                                                                                                                                                       | Default                                 | Examples                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
|:------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| width             | Image width                                                                                                                                                                                 | 50%                                     | width=35%, width=200px, width=3cm, width=2.5in                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| height            | Image height. If omitted, filter may derive it from intrinsic aspect ratio when width is known.                                                                                             | auto                                    | height=1.4in, height=120px                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| position          | Horizontal position relative to page                                                                                                                                                        | center                                  | Options: left, center, right, float-left, float-right; floats are text-wrapped. <br/>Examples: position=center, position=float-right                                                                                                                                                                                                                                                                                                                                                  |
| h_padding         | Horizontal separation between image and surrounding text                                                                                                                                    | 0.15in                                  | h_padding=0.15in, h_padding=4mm, h_padding=10px, etc.                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| v_padding         | Vertical separation between image and surrounding text                                                                                                                                      | 0.15in                                  | v_padding=0.12in, v_padding=.3cm, v_padding=9px, etc.                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| fill              | (SVG only) Recolors SVG fill. Accepts hex values or accent tokens.                                                                                                                          | none                                    | fill=#1e3a5f, fill=accent-dark, fill=accent-light                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| stroke_color      | (SVG only) Recolors SVG stroke. Accepts hex values or accent tokens.                                                                                                                        | none                                    | stroke_color=#17304e, stroke_color=accent-darker                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| stroke_width      | (SVG only) Overrides SVG stroke width.                                                                                                                                                      | none                                    | stroke_width=1, stroke_width=1.2, stroke_width=2px                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| cap_width         | Width of caption. If percent, relative to image width                                                                                                                                       | 90%                                     | cap_width=100%, cap_width=250px, cap_width=1in, etc.                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| cap_space         | Space between caption and image                                                                                                                                                             | 0.15in                                  | Example: cap_space=0.12in                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| cap_position      | Caption vertical position relative to image                                                                                                                                                 | above                                   | Options: above, below <br/>Example: cap_position=below                                                                                                                                                                                                                                                                                                                                                                                                                                |
| cap_h\_position   | Caption horizontal alignment relative to image (caption itself may only be above or below)                                                                                                  | center                                  | Options: left, center, right <br/>Example: cap_h\_position=left                                                                                                                                                                                                                                                                                                                                                                                                                       |
| cap_text_align    | Caption text alignment                                                                                                                                                                      | left                                    | Options: left, center, right <br/>Example: cap_text_align=left                                                                                                                                                                                                                                                                                                                                                                                                                        |
| cap_text_size     | Allows tweak of caption text size relative to body text                                                                                                                                     | small                                   | Options: small, normal, large <br/>Example: cap_text_size=normal                                                                                                                                                                                                                                                                                                                                                                                                                      |
| cap_text_font     | If specified, font must be a registered system font; use sparingly                                                                                                                          |                                         | Options may include any system font. <br/>Examples: cap_text_font=Helvetica, cap_text_font=Arial, cap_text_font=Times, etc.                                                                                                                                                                                                                                                                                                                                                           |
| cap_text_style    | Caption text style                                                                                                                                                                          | plain                                   | plain, italic, bold, oblique, bold-oblique                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| cap_label         | Allows specifying a numbered custom label that appears before caption                                                                                                                       | none                                    | Options may include any string. For example, ‘cap_label=“Figure”’ will result in a label like “Figure 4”. <br/>‘cap_label=“Photo”’ will produce a label like “Photo 1”, etc. Note: You must enclose your label within quotes, e.g., “My Photo”.                                                                                                                                                                                                                                       |
| cap_label_sep     | Allows specifying a custom separator character(s) between the numbered custom label and caption.                                                                                            |   “: ”                                  | By default, label and caption are separated by a colon followed by a space character, like this: <br/>“Figure 4: My caption…” <br/>Ensure you enclose your custom separator within quotes if it will contain any space character and use the underscore character to indicate the space. For example, the following shows a custom separator, a hyphen surrounded by space characters: <br/>‘cap_label_sep=“\_-\_”’ <br/>It will appear as, for example, <br/>“Photo 2 - My caption…” |
| close_frame       | Legacy/unmanaged PDF images only. Inserts stretchable vertical space, which can create large gaps; does not reliably clear a wrap. Ignored for managed images.                              | false                                   | close_frame=true                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| adjust_frame_ht   | Legacy/unmanaged PDF images only. Integer adjustment to the estimated wrap-line count, from -99 through 99. Used directly if no baseline can be estimated. Ignored for managed images.      | 0 adjustment when baseline is available | adjust_frame_ht=-2, pdf.adjust_frame_ht=1                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| pdf_anchor_strict | Legacy/unmanaged PDF images only. Controls whether the legacy float may move to fit the page. Ignored for managed images.                                                                   | false                                   | pdf_anchor_strict=true                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| md_cap_ht_adj     | (Markdown/gfm documents only) — Allows tweaking the height of the vertical caption container, should you find a caption failing to be contained properly. Values may be between -20 and 20. |                                         | Examples: md_cap_ht_adj=3, md_cap_ht_adj=-4                                                                                                                                                                                                                                                                                                                                                                                                                                           |

### Document-level PDF options

| Parameter           | Notes                                                                                                                            | Default     | Examples                  |
|:--------------------|:---------------------------------------------------------------------------------------------------------------------------------|:------------|:--------------------------|
| pdf_image_layout    | Top-level YAML metadata, not an image attribute. Selects coordinated or legacy PDF/LaTeX layout.                                 | coordinated | pdf_image_layout: legacy  |
| flowing_inline_code | Top-level YAML boolean. Allows inline code to wrap at the available line width in PDF/LaTeX. Does not change fenced code blocks. | false       | flowing_inline_code: true |

## Supports header YAML *papersize* and *geometry* parameters

Papersize can be specified as any of

-   letter
-   legal
-   ledger
-   tabloid
-   executive
-   ansi c
-   ansi d
-   ansi e
-   a0
-   a1
-   a2
-   a3
-   a4
-   a5
-   a6
-   a7
-   a8

For example

    ---  
    title: "Plan for Controlling Weather"
    papersize: "letter"
    geometry: "left=1in, right=1in, top=.75in, bottom=.75in, footskip=1cm"
    output:
      pdf_document:
        template: "./templates/eisvogel.latex"
        pandoc_args: ["--lua-filter=place-image.lua"]
    params:
      author: Your Name
    ---

# Setting up to use

It is assumed the user already has installed Pandoc. If not, information
is provided [here](https://pandoc.org/installing.html).

If you intend to also create pdf or LaTeX documents, you will also need
to have *LaTeX* installed. Click
[here](https://www.latex-project.org/get/) for more information.

You should place your markdown document into a folder along with the
place-image.lua pandoc filter and supporting folders.

<a id="fig_2"></a><p align="left"><img src="./images-md/1-px.png" width="23.0%" height="32.4px" align="left"><img src="./images-md/1-px.png" width="23.0%" height="32.4px" align="right"><span style='font-family:; font-style:plain; font-size:medium; '><span style='font-style:normal; font-weight:normal; '>Figure 1:</span> This illustrates how your files should be organized.</span></p><p align="center"><img src="./images-md/files-organization.png" width="60.0%"></p>

# Invoking filter from Pandoc

This filter can be invoked on the command line with the “–lua-filter”
option, e.g., “--lua-filter=place-image.lua”. An example might be

`pandoc -f markdown -t html myfile.md -o myfile.html --css=./css-md/mdstyles.css --template=templates/default.html5 --lua-filter=./place-image.lua -s`

Alternatively, if you are working within an environment like R-Studio
that runs Pandoc, it may be included in the YAML header, for example,

<pre><code>
---
title: \"My extraordinarily beautiful document\" 
output:
  html_document:
<span style="color:#45c">    pandoc_args: [\"--lua-filter=place-image.lua\"]</span>
---
</code></pre>

## Maintaining this documentation

Edit `README-master.Rmd`, not the generated `readme.md`. The RMarkdown
source retains Pandoc image attributes and format-specific examples that
cannot be represented faithfully as editable GFM source. Regenerate the
GitHub version from the repository directory (the output spelling
matches the tracked filename):

``` r
rmarkdown::render("README-master.Rmd",
                  output_format = "md_document",
                  output_file = "readme.md")
```

## Inline and fenced code

Fenced code blocks are left to Pandoc’s normal code-block handling. They
are not converted into image-placement markup.

For PDF/LaTeX, inline code uses the filter’s shaded monospace rendering.
To allow it to flow within the available width rather than use the
legacy fixed-character segmentation, add:

``` yaml
flowing_inline_code: true
```

This setting affects inline code only. A custom LaTeX template must load
`xcolor` and define `light-gray`; the supplied templates include that
definition.

## Optional renderer integration

These environment variables are intended for applications invoking
Pandoc, not for individual image attributes:

-   `HOAKIT_RSVG_BIN`, or `RSVG_BIN` as a fallback: path to the
    `rsvg-convert` executable.
-   `HOAKIT_PDF_IMAGE_DIR`: an existing writable directory for generated
    PDF image assets. Keep it available until LaTeX finishes; the
    calling application owns its cleanup.
-   `HOAKIT_IMAGE_PALETTE`: space-separated color assignments such as
    `accent=#1e3a5f accent-dark=#17304e`, applied after YAML palette
    values.

# Considerations for floating images in markdown/gfm documents

<a id="fig_3"></a><figure><img src="./images-md/happy-face-doc.png" align="right" width="40.0%"><img src="./images-md/1-px.png" width="14.4" height="86.4px" align="right"><figcaption style="margin-left:10%"><span style='font-family:; font-style:plain; font-size:medium; '><span style='font-style:normal; font-weight:normal; '>Figure 2:</span> Now you can place and caption your images and illustrations wherever and however you like!</span><br><br></figcaption></figure>
<!-- simulated-blank-line -->

Natively (without the place-image filter), Pandoc does not create
floated images for markdown documents and some *flavors* of markdown
further limit image and caption formatting. The place-image filter does
allow images to be floated with most markdown *flavors* but with some
limitations.

Any captions for floated images may appear only alongside, rather than
above or below. Also, precise spacing with *v-padding* and *h-padding*
may be disabled.

Should you find a caption failing to be contained properly, the
parameter *md_cap_ht_adj* is provided to allow tweaking the invisible
container height. Try any value between -20 and 20. For example:

`md_cap_ht_adj=3`, `md_cap_ht_adj=-4`

<a name="using-wrapfig"></a>

# Special considerations for floating images in LaTeX/pdf documents

## Include these packages

For Pandoc conversion into LaTeX and PDF, the template must provide the
required image-layout packages. The supplied templates include
`wrapfig`, `adjustbox`, and `needspace`; custom templates should provide
them too.

`\usepackage{layouts}` allows calculating width relative to LaTeX/pdf
page width

`\usepackage{wrapfig}` enables text wrap-around of figures

`\usepackage[export]{adjustbox}`must include to enable additional
positioning

`\usepackage{needspace}` to enable orphan protection

The following template versions are included on this site for Pandoc
conversion into LaTeX/PDF documents. If you use `layouts` commands in a
custom document, ensure that package is loaded as well:

-   default.latex — The default LaTeX template by Pandoc author John
    MacFarlane, to which I added those statements.
-   eisvogel.latex — The LaTeX template by Pascal Wagler, based upon
    template by Pandoc author John MacFarlane. This is a superb LaTeX
    template I prefer for its expanded capabilities.

## Issues in LaTeX/pdf documents

There are some known issues when floating images (with text wrap) for
pdf and LaTeX documents that may elicit every disease known to medical
science. Factors such as image location, caption length and proximity to
a table can cause problems. Ensure you review the caveats and hints
below if you plan to output to PDF/LaTeX.

### Coordinated PDF layout

Coordinated layout is the default. You can state the choice explicitly
in top-level YAML:

``` yaml
pdf_image_layout: coordinated
```

A **managed image** is a top-level paragraph’s first inline element,
configured as `float-left` or `float-right`, and the only wrapped-image
candidate in that paragraph. Ordinary standalone captioned images
represented as simple Pandoc figures can also qualify. Inline icons are
excluded.

For these images, the filter:

-   Measures the image and caption and reserves space for them, nearby
    body text, and consecutive headings immediately before the image.
-   Uses a nonmoving wrap and closes unfinished wraps before headings,
    lists, tables, another wrapped image, and other incompatible blocks.
-   Falls back to a scaled, nonwrapped image when the measured image and
    reserved space cannot fit on a page.
-   Uses ragged-bottom pages to avoid stretching vertical gaps merely to
    fill the page.

Images inside lists or tables, paragraphs containing multiple wrapped
images, and more complex figure structures are not managed by this pass.
They retain the existing image-layout path. Coordinated mode is not a
guarantee of perfect layout; review the final PDF, especially near page
breaks.

### Migrating an existing document

Start with coordinated mode and keep your image widths, captions, and
alignment settings. For managed images, `close_frame`,
`adjust_frame_ht`, and `pdf_anchor_strict` no longer control the
resulting layout. Those options can still matter for unmanaged images,
so do not remove them indiscriminately.

The standalone filter reserves space for preceding headings without
needing `keep_with_next`. In the HOA application, the separate heading
filter recognizes the internal `hoa-pdf-image-reserved` class and omits
its duplicate reservation. Other heading filters may need equivalent
coordination; this repository does not include that application-specific
filter.

To compare against the earlier behavior, select:

``` yaml
pdf_image_layout: legacy
```

This switches off coordinated layout for PDF/LaTeX only. It does not
undo the SVG, cross-reference, or code-handling fixes.

### Legacy and unmanaged-image adjustments

For an image still using the legacy path, first try changing its width
or moving it away from a difficult page boundary. If the wrap extends
too far or ends too early, try a small relative line adjustment:

``` markdown
![My caption](my-image.jpg){position=float-right width=40% pdf.adjust_frame_ht=-2}
```

With an estimated wrap height, `-2` removes two lines and `1` adds one
line; these are not total image heights. `close_frame=true` inserts
stretchable space and may create large blank areas, so it should not be
used as a general fix for wrapping.

### Avoiding issues

#### Use percentage for image width

The fewest issues should be encountered by using percentage (“`%`”)
rather than indicating image width using “in”, “cm”, “mm”, or “px”. For
example:

`width=40%`

#### Avoid placing floated images too close together

In legacy mode or for unmanaged images, LaTeX may move a float near a
page boundary and cause overlap with another image. Coordinated mode
clears a previous wrap before starting the next managed image, but
closely spaced images still deserve a visual check.

#### Don’t place images by tables

LaTeX seems to get confused if it finds a floated image where any part
of a table may wrap around it. Better keep tables and images apart.

A wrapped image that causes text from a table to float around it may
cause a margin below it to change. Move or resize the image to ensure
its bottom does not extend into a table.

#### Review headings near floated images

Coordinated mode reserves preceding headings and clears wraps before
following headings. Legacy and unmanaged images do not receive those
protections; move or resize them when a heading separates from its text.

#### Don’t override the *pdf-anchor-strict* default

For legacy and unmanaged images, *pdf_anchor_strict* defaults to
*false*, allowing LaTeX to move a float to fit the page. Strict
anchoring can cause margin collisions. Managed images use coordinated
placement instead and ignore this setting.

### Use the format-specific *‘`pdf.`’* prefix for PDF/LaTeX image parameters

For pdf and LaTeX documents, you’ll want to make liberal use of the
document type prefix *‘pdf.’* with your image parameters. This will
cause the parameter value to override a default or specified value for a
PDF/LaTeX image. For example, if you’ve specified a width of 50% for a
*float-right* image but the pdf version extends below the bottom margin,
you may be able to resolve the issue by specifying a different image
width for PDF/LaTeX documents, like this:

`![My caption](my-image.jpg){position=float-right width=50% pdf.width=35% cap_label="My Figure"}`

This should cause the image to appear at 35% width for a pdf or LaTeX
doc format, while it will appear at 50% width for any other doc format.

Alternatively, you may elect not to float the image in a PDF/LaTeX doc
with the position parameter like this:

`![My caption](my-image.jpg){position=float-right pdf.position=center width=40% cap_label="My Figure"}`

The `prefix` modifier can be a powerful means of adjusting images that
appear problematic in pdf (or other) formats.

#### I hope you find some of this useful. I welcome any corrections, feedback and suggestions!

George
