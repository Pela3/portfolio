---
name: Lucas Palacios · Pasaporte de proyectos
description: A personal portfolio printed as a passport, with a data page for the person and visa stamps for the work.
colors:
  tapa: "#14213a"
  tapa-2: "#1c2c4b"
  tapa-linea: "#2b3c5e"
  tapa-texto: "#c9d1e0"
  oro: "#c9a45c"
  papel: "#f3efe4"
  papel-2: "#e9e3d3"
  papel-linea: "#d8d0bc"
  tinta: "#1c2433"
  tinta-texto: "#323b4b"
  suave: "#535c6c"
  azul: "#1f4f86"
  bordo: "#8a2b3a"
  verde: "#2c6a48"
  ocre: "#74500a"
typography:
  display:
    fontFamily: "Instrument Serif, Georgia, serif"
    fontSize: "clamp(40px, 4.6vw, 64px)"
    fontWeight: 400
    lineHeight: 0.98
    letterSpacing: "-0.015em"
  headline:
    fontFamily: "Instrument Serif, Georgia, serif"
    fontSize: "clamp(30px, 3.1vw, 42px)"
    fontWeight: 400
    lineHeight: 1.06
    letterSpacing: "-0.01em"
  title:
    fontFamily: "Instrument Serif, Georgia, serif"
    fontSize: "25px"
    fontWeight: 400
    lineHeight: 1.1
  body:
    fontFamily: "Geist, system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.6
    fontFeature: "\"tnum\""
  body-lead:
    fontFamily: "Geist, system-ui, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.55
  data:
    fontFamily: "Geist Mono, ui-monospace, monospace"
    fontSize: "15.5px"
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: "0.03em"
  label:
    fontFamily: "Geist Mono, ui-monospace, monospace"
    fontSize: "11px"
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: "0.14em"
  mrz:
    fontFamily: "Geist Mono, ui-monospace, monospace"
    fontSize: "min(15.5px, calc(100cqi / 34.5))"
    fontWeight: 500
    lineHeight: 1.55
    letterSpacing: "0.16em"
  stamp:
    fontFamily: "Archivo, Geist, sans-serif"
    fontSize: "clamp(20px, 2vw, 26px)"
    fontWeight: 800
    lineHeight: 1.02
    letterSpacing: "0.02em"
    fontVariation: "\"wdth\" 112"
  stamp-legend:
    fontFamily: "Geist Mono, ui-monospace, monospace"
    fontSize: "11px"
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: "0.12em"
  signature:
    fontFamily: "Instrument Serif, Georgia, serif"
    fontSize: "30px"
    fontWeight: 400
    lineHeight: 1
rounded:
  chip: "4px"
  button: "6px"
  page: "10px"
  stamp: "10px"
  cover: "12px"
  phone: "28px"
  pill: "999px"
spacing:
  hairline: "1px"
  xs: "8px"
  sm: "10px"
  md: "14px"
  lg: "22px"
  xl: "28px"
  spread-gap: "56px"
  page-pad: "clamp(24px, 3.4vw, 46px)"
components:
  button-primary:
    backgroundColor: "{colors.tapa}"
    textColor: "{colors.papel}"
    rounded: "{rounded.button}"
    padding: "14px 20px"
  button-primary-hover:
    backgroundColor: "{colors.azul}"
    textColor: "{colors.papel}"
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.tapa}"
    rounded: "{rounded.button}"
    padding: "14px 20px"
  stamp-rect:
    backgroundColor: "transparent"
    textColor: "{colors.azul}"
    typography: "{typography.stamp-legend}"
    rounded: "{rounded.stamp}"
    padding: "11px 18px"
  stamp-round:
    backgroundColor: "transparent"
    textColor: "{colors.bordo}"
    rounded: "50%"
    size: "180px"
  page:
    backgroundColor: "{colors.papel}"
    textColor: "{colors.tinta}"
    padding: "{spacing.page-pad}"
  ficha-cell:
    backgroundColor: "{colors.papel}"
    textColor: "{colors.tinta}"
    typography: "{typography.data}"
    padding: "10px 12px"
  chip:
    backgroundColor: "transparent"
    textColor: "{colors.tinta}"
    rounded: "{rounded.chip}"
    padding: "7px 11px"
  chip-learning:
    textColor: "{colors.ocre}"
  language-toggle:
    backgroundColor: "transparent"
    textColor: "{colors.tapa-texto}"
    rounded: "{rounded.pill}"
    padding: "7px 11px"
  language-toggle-active:
    backgroundColor: "{colors.papel}"
    textColor: "{colors.tapa}"
  top-bar:
    backgroundColor: "{colors.tapa}"
    textColor: "{colors.tapa-texto}"
    padding: "16px clamp(16px, 4vw, 48px)"
  back-cover:
    backgroundColor: "{colors.tapa-2}"
    textColor: "{colors.oro}"
    rounded: "{rounded.cover}"
    padding: "56px 32px 46px"
---

# Design System: Lucas Palacios · Pasaporte de proyectos

## Overview

**Creative North Star: "The Project Passport"**

The whole page is one passport opened spread by spread on a navy cover. Every spread is two pages of security-paper cream meeting at a gutter: the first is the data page (photo slot, bilingual data fields, signature, one serif sentence, a machine-readable zone at the foot); the rest are visa pages, where each project is entered with an inked stamp and read like a visa: what it does, a small data ficha, and a link out. The visitor never leaves the document metaphor; contact is "applying for a visa".

Density is that of an official document: small monospaced labels in bilingual pairs, generous paper margins, one serif voice per page. Colour comes only from the materials a passport has: the navy cover, the cream paper with a two-ink guilloche, and four stamp inks. Nothing glows, nothing is gradient-washed; depth is the physical depth of a book lying open.

**Key Characteristics:**
- A navy ground (the cover) with cream two-page spreads (the paper) as the only containers.
- Fine two-ink guilloche (blue and oxblood waves at 11% opacity) printed into every page.
- Bilingual labels ("Apellido / Surname") set in Geist Mono caps; ES/EN swaps copy in place.
- Four stamp inks, one per project, carried from the stamp into that project's icons and accents.
- Instrument Serif as the single human voice; Archivo 800 wide caps only inside stamps.
- One motion: a stamp presses into the page once as it enters view.

## Colors

A document palette: navy cover, cream security paper, dark printing ink, and four rubber-stamp inks.

### Primary
- **Passport Cover Navy** (tapa): the page ground, the sticky top bar, primary buttons, the theme colour. It is the book's cover, so it surrounds every spread.
- **Cover Board** (tapa-2) and **Cover Seam** (tapa-linea): the back cover panel and the hairlines on the cover (bar border, toggle outline, scrollbar).
- **Cover Print** (tapa-texto): text set on the navy cover.
- **Foil Gold** (oro): the cover's foil. The brand dot, the back-cover crest and title, and the focus ring on navy. Never used on paper.

### Secondary (stamp inks)
- **Entry Blue** (azul): Smbrut and the online-ordering visa; primary button hover; text selection; one of the two guilloche inks.
- **Oxblood** (bordo): atajito and the custom-tools visa; the italic emphasis inside serif sentences; the focus ring on paper; the second guilloche ink.
- **Visa Green** (verde): Aldana and the website visa; the availability dot; the "copied" confirmation.
- **Pending Ochre** (ocre): Travel Planner and anything in progress (dashed stamps, the "learning" chip). Deep enough (#74500a) to read as text on cream.

### Neutral
- **Security Paper** (papel), **Paper Shade** (papel-2), **Paper Rule** (papel-linea): page surface, and the 1px rules and ficha grid lines.
- **Printing Ink** (tinta): headings, data values, strong rules (1.5px table and list heads).
- **Body Ink** (tinta-texto): running paragraphs on paper (lead copy, table cells, about text).
- **Faded Ink** (suave): labels, running heads, folios, captions.

### Named Rules
**The Materials-Only Rule.** Every colour must be a material the passport has: cover, foil, paper, ink, or one of the four stamp inks. No new hue enters without a new material to justify it.

**The One Ink Per Visa Rule.** A project owns one stamp ink, set as `--c` on its page; its stamp, check icons and service-table tag all draw from it. Ochre is reserved for unfinished work.

**The Foil Stays On The Cover Rule.** Gold appears only on navy. On paper, the accent is oxblood.

## Typography

**Display Font:** Instrument Serif (with Georgia, serif)
**Body Font:** Geist (with system-ui, sans-serif)
**Label/Mono Font:** Geist Mono (with ui-monospace, monospace)
**Stamp Font:** Archivo at weight 800 and 112% width (with Geist, sans-serif)

**Character:** A quiet literary serif speaks as Lucas; a monospace types the document's fields like a passport printer; wide heavy caps exist only as rubber-stamp lettering. Geist carries plain reading copy between them. All fonts are self-hosted woff2 with latin and latin-ext subsets. Numerals are tabular throughout.

### Hierarchy
- **Display** (400, clamp(40px, 4.6vw, 64px), 0.98): the visa title on each project page, balanced.
- **Headline** (400, clamp(30px, 3.1vw, 42px), 1.06, max 22ch): the voice sentence on the data page and section openers (services, contact), with one italic oxblood phrase.
- **Title** (400, 25px, 1.1): service names in the visa table. The about statement uses the same serif at clamp(24px, 2.3vw, 30px).
- **Body** (400, 16px, 1.6, max 60ch) and **Body Lead** (17px, 1.55, max 58ch): explanatory paragraphs; the visa check list sits at 15.5px.
- **Data** (600 mono, 15.5px, 0.03em): passport field values in caps; ficha values at 14px; contact values at 16px.
- **Label** (500 mono, 11px, 0.12 to 0.16em, uppercase): field labels, running heads, folios, captions, table heads.
- **MRZ** (500 mono, fluid to 34.5 characters per page width, 0.16em, no wrap): two lines of `<`-padded machine text at the foot of the data page.
- **Stamp** (Archivo 800, clamp(20px, 2vw, 26px), 112% width): the project name inside a stamp, between two 11px mono legend lines.
- **Signature** (Instrument Serif italic, 30px): the hand-signed name under the photo.

### Named Rules
**The Bilingual Field Rule.** Data labels print both languages, "Spanish / English", the way a passport does; running copy carries both languages in the markup and swaps in place.

**The Stamp Lettering Rule.** Archivo wide caps are rubber-stamp lettering. They appear inside a stamp border and nowhere else.

**The One Voice Rule.** Each page carries at most one serif statement; everything else is data or plain copy.

## Layout

The page is a stack of spreads (max 1240px, centred, 56px apart) on the navy ground, under a sticky translucent top bar with the name, section links and the ES/EN toggle. Each spread is a two-column grid of equal pages meeting at a 1px gutter line, with an inset shadow on each page's gutter edge to curve the paper into the binding. Pages are flex columns with clamp(24px, 3.4vw, 46px) padding and a 640px minimum height: a running head at the top (mono caps, page number right), content, and a folio pushed to the foot.

The data page uses a photo column of 150 to 200px beside the field list. The first visa page places four stamps absolutely, each at its own rotation, filling the free area above the actions. Project spreads pair a visa page (stamp, title, lead, check list, ficha, link) with an evidence page (a browser screenshot in a frame, or two phones offset 44px). Spreads may hold two visas, each a stacked "doble" of text and screenshot.

Below 980px a spread becomes one column: pages stack, the gutter becomes a dashed tear between them, the nav links hide, and a duplicated action row appears under the voice sentence. Below 560px stamps leave absolute placement and flow into a two-column grid, the photo column narrows to 104px, fichas drop to two columns, and buttons stretch to share the row.

## Elevation & Depth

Depth is physical: a book lying open on a dark desk. The cover is flat; spreads lift off it with one long soft drop and a 2px dark edge that reads as the page block's thickness. Paper is curved toward the gutter with inset shadows, not separated by borders. Evidence on the paper (screenshots, phones) casts a short shadow, as if laid on the page. Stamps have no shadow at all: ink multiplies into the paper.

### Shadow Vocabulary
- **Spread lift** (`box-shadow: 0 2px 0 rgba(0,0,0,.25), 0 40px 80px -30px rgba(0,0,0,.65)`): every spread and the back cover.
- **Gutter curve** (`box-shadow: inset -28px 0 36px -30px rgba(20,33,58,.45)` on the left page, mirrored on the right): the binding. Rotates to top and bottom edges when stacked.
- **Laid-on evidence** (`box-shadow: 0 1px 0 rgba(0,0,0,.04), 0 22px 40px -22px rgba(20,33,58,.5)`): screenshot frames; phones use `0 22px 40px -20px rgba(20,33,58,.6)`.

### Named Rules
**The Ink Has No Shadow Rule.** Stamps sit in the paper, never on it: multiply blend, 0.9 opacity, a turbulence displacement filter for the rubber edge, and no box-shadow.

## Shapes

Pages have softly rounded outer corners (10px) clipped by the spread; the back cover is 12px. Controls are near-square: buttons 6px, chips and the copy button 4px. Stamps are either rounded rectangles with a 3px ink border (10px radius) or circles (180px, 3px border plus an inner 1.5px ring 10px in). A dashed stamp border means "not yet issued": in-progress work and the open invitation on the contact page. Each stamp sits at its own small rotation (-6 to 7 degrees). The only full pill is the ES/EN toggle on the cover.

## Components

### Buttons
Printed, firm, and plain.
- **Shape:** gently squared (6px), 1.5px navy border, Geist 600 15px, 14px by 20px, with a 16px trailing line icon (arrow for in-page, out-arrow for external).
- **Primary:** cover navy fill with paper text; hover shifts to Entry Blue fill and border.
- **Secondary:** transparent with navy text and border; hover adds a 6% navy wash.
- **Press:** 1px downward nudge. Focus: 2px oxblood outline at 3px offset on paper.

### Stamps (signature component)
Rubber-stamp marks that double as the project navigation.
- **Structure:** a mono legend line (entry type), the project name in Archivo wide caps, a mono date or place line.
- **Colour:** one ink per project (`--c`), applied as text and border, multiplied into the paper at 0.9 opacity with the ink filter.
- **Variants:** rectangle, round, dashed (pending). A fixed stamp heads each visa page in flow; loose stamps on the first visa page are links.
- **Hover:** opacity to 1 and scale 1.03, keeping the rotation.
- **Motion:** on first entry into view (60% visible) each stamp presses once: from 1.35 scale, blurred and transparent, to rest in 0.55s on cubic-bezier(.16,1,.3,1), staggered 120ms within a group of four. It never replays. With reduced motion the press and hover transition are removed and stamps render at rest.

### Visa Ficha
The project's data box.
- **Style:** a three-cell grid separated by 1px paper-rule gaps inside a 1px paper-rule border; cells on paper, 10px by 12px.
- **Content:** a mono 11px caps label over a mono 600 14px value (stack, commits, status). Two columns on phones.

### Data Fields
- **Style:** a definition list, 13px apart; bilingual mono caps label in faded ink over a mono 600 caps value. Availability carries a green dot with a soft 3px halo.

### Chips
- **Style:** mono 600 12.5px, 1.5px ink border, 4px radius, no fill. A skill still being learned is dashed and ochre.

### Application List (contact)
- **Style:** rows ruled in paper-rule under a 1.5px ink head rule: mono caps label, mono 600 16px value, and a trailing copy button or out-arrow. The copy button turns green with "Copied" for 1.8s.

### Navigation
- **Style:** sticky bar on 90% cover navy with an 8px backdrop blur and a seam bottom border. Name in Geist 600 15px with a gold dot; links in 13px caps at 0.12em, cover print colour, white on hover. The ES/EN toggle is a pill of two mono buttons; the active language is a paper chip with navy text. Links hide below 980px.

### Back Cover
The passport closes: a navy board with a gold double-ring crest, a mono caps line spaced at 0.3em, and the full name in the serif at 40px.

## Do's and Don'ts

### Do:
- **Do** keep every surface either cover navy or security paper; new sections are new spreads with a running head and page number.
- **Do** give each new project one stamp ink and set it as `--c` on its visa page so icons and tags inherit it.
- **Do** print data labels bilingually ("Estado / Status") in 11px mono caps, and give every visible string a `data-en` counterpart.
- **Do** use a dashed stamp and Pending Ochre for anything not live yet.
- **Do** honour reduced motion: stamps render at rest, smooth scrolling is off.
- **Do** set evidence (screenshots, phone captures) on the paper with the laid-on shadow, captioned in mono caps.

### Don't:
- **Don't** use Archivo wide caps outside a stamp border.
- **Don't** put gold on paper or stamp inks on the cover.
- **Don't** give stamps a drop shadow or replay the stamp press on scroll.
- **Don't** add a colour, gradient wash or glow that is not a passport material.
- **Don't** set a second serif statement on a page that already has one.
