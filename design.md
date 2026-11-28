# Website design system

This site uses a small, hand-written design system rather than a UI framework. The portfolio (`index.html`) and the `day-7.html` training page share the same editorial visual direction: warm paper-like surfaces, expressive serif headlines, quiet monospace labels, thin rules, and generous spacing. Styles are currently embedded in each page, so this document describes the conventions to follow when extending the site.

## Design principles

- **Editorial and personal:** large serif headlines and concise copy create the feel of a personal journal or portfolio.
- **Quiet hierarchy:** small uppercase labels, muted metadata, and thin borders support the main content without competing with it.
- **Space is part of the layout:** use generous section spacing and readable line lengths; avoid dense dashboard-style UI.
- **Useful motion only:** keep transitions subtle and avoid adding animation unless it helps explain an interaction.
- **Responsive by default:** keep navigation, grids, and content readable on narrow screens.

## Color tokens

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | `#F5F4F0` | `#111110` | Main page background |
| `--bg2` | `#ECEAE4` | `#1A1A18` | Secondary surfaces and panels |
| `--ink` | `#111111` | `#F0EFE9` | Headings and primary text |
| `--ink2` | `#333330` | `#C8C7C0` | Body and supporting text |
| `--muted` | `#888880` | `#666660` on portfolio; `#888880` on day-7 | Labels and secondary metadata |
| `--rule` | `#D8D7D2` | `#2A2A28` | Dividers and borders |
| `--blue` | `#0000EE` | `#6699FF` | Links and interactive emphasis |

The workout page also defines `--green` (`#456B50` light, `#9DBB9D` dark) for training-day markers and its main title accent. Use this as a page-specific accent; blue remains the site's general link color.

## Typography

The site loads three Google Fonts:

- **DM Sans** for body copy and general interface text. Use regular weights for navigation and 300 weight for longer descriptive text.
- **DM Serif Display** for large, expressive headings and section titles. Italic styling is used sparingly for emphasis.
- **IBM Plex Mono** for navigation, section labels, dates, tags, exercise prescriptions, and other compact metadata. Labels are usually uppercase with added letter spacing.

Keep heading scale fluid with `clamp()` where appropriate. The portfolio hero uses very large display type; secondary headings should step down clearly rather than compete with it.

## Layout and components

- **Navigation:** simple horizontal wordmark and text links. The portfolio navigation is fixed; the workout page navigation is sticky and separated with a bottom rule.
- **Content width:** portfolio content uses section rows and a restrained reading width (roughly 900–960px). The workout page uses a centered 1120px maximum width.
- **Sections:** separate major content with generous vertical padding and thin top borders where needed.
- **Labels:** use a leading dash or small uppercase mono text to identify sections and metadata.
- **Entries and exercise rows:** rely on typography, alignment, and separators instead of shadows or heavy cards. Keep link affordances clear.
- **Panels:** reserve the secondary background for contained supporting areas, such as project previews, weekly day links, and the recovery note.
- **Theme:** pages use `data-theme="light"` / `data-theme="dark"` on the root element and persist the choice in `localStorage` under `theme`.

## Responsive behavior

- The portfolio adjusts its layout at **860px** and **560px**: navigation and page gutters tighten, multi-column sections stack, and the project preview becomes a single column.
- The workout page adjusts at **760px** and **430px**: the weekly schedule changes from six columns to three, workout metadata and rows compress, and page gutters shrink.
- On small screens, preserve comfortable tap targets and prevent exercise names or prescriptions from colliding. Let content stack before reducing type to unreadable sizes.

## Implementation notes

1. Reuse the token names above when adding page-specific styles; keep light and dark values paired.
2. Preserve the site's serif / sans / mono roles rather than introducing another font family.
3. Favor whitespace, thin rules, and restrained color accents over shadows, gradients, or decorative UI.
4. Keep interactions accessible: links should be recognizable, controls should have labels, and external links should use safe `rel` attributes.
5. The styles are currently duplicated inside the HTML pages. If the site grows, consider extracting shared tokens, fonts, navigation, and theme behavior into shared CSS and JavaScript files.

## Current files

- `index.html` — personal portfolio and primary site styles.
- `day-7.html` — workout plan, following the same palette and type system with a green training accent.
- `styles.css` — legacy stylesheet; the two pages above currently define their main styles inline.
