# Brand Resolution

How `01_brief-sources` settles the brand before any slide is designed. The result is one brand profile
(`output/brand/brand.md`, in the shape of `_config/brand/brand.md`), a record of where each aspect came
from (`output/brand/brand-sources.md`) and the files it uses (`output/brand/assets/`).

## Aspects
| Aspect | What it settles |
| --- | --- |
| Identity | organization or brand name, logo files, logo placement |
| Color | primary, secondary, accent, text, background, emphasis, "changed" color |
| Type | headline and body fonts, with fallbacks |
| Iconography | icon set and its style |
| Imagery | photo or illustration style |
| Tone of voice | how the brand writes; terms to use or avoid |
| Visual template | the `.potx` / `.pptx` the theme comes from, and the design style |

## Order of precedence
Stop at the first step that settles every aspect. Later steps fill only what is still open.

1. **Existing package.** `_config/brand/brand.md` is filled in. Copy `_config/brand/` into
   `output/brand/` as it is and record "existing package" as the source of each filled aspect. No search,
   no questionnaire.
2. **Stored elsewhere.** If it is blank, ask the operator once: "Do you have a brand package or brand
   profile from an earlier deck? Where is it stored?" If they give a location, read the package from
   there and copy it into `output/brand/`.
3. **Operator's links and files.** Brand materials the operator gave: links in the brief's Brand field or
   in `_config/brand/links.md`, and files they put in `_config/brand/`. Read each and take what it
   settles.
4. **Quick search.** For aspects still open, search for the organization's official material: brand or
   identity guidelines, press or media kit, published presentation templates, the official website's own
   styling. Use official sources only. Look no more than a few minutes per aspect. Internal sites the
   agent cannot reach are not searched: list them as a question for the operator instead.
5. **Ask for the rest.** Put the remaining aspects to the operator using `setup/questionnaire.md`'s
   questions for those aspects only.

On a rerun of this stage (the evidence loop), keep `output/brand/` as it is unless the operator asks to
redo it.

## Rules
- **Never invent a brand value.** A hex value, font name or rule comes from a source, or the field says
  `[not found]`. Sampling a color from an official logo or template file is allowed; record it as
  "sampled from <file>".
- **Record the source of every value** in `brand-sources.md` and in the profile's Source column.
- **Copy, don't link, the files the deck needs:** logo, template, icons. Put them in `output/brand/assets/`
  and name them in the profile. Record each file's usage terms where the source states them. If a file
  cannot be downloaded, list it as a question for the operator.
- **Brand never sets structure.** A template's slide layouts are not used; only its theme.

## `brand-sources.md` shape
| Aspect | Source used | Location (file in `assets/` or URL) | Found by (package / operator / search / questionnaire) | Status (settled / partial / not found) | Note |
| --- | --- | --- | --- | --- | --- |

Below the table, list any question still open for the operator.
