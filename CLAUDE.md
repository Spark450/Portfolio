# Portfolio website

Mark Elamatha's design portfolio. A plain static site served by GitHub Pages from the `main` branch. No build step.

## Files

- `index.html`: home page (hero with release timeline and key numbers, list of work, point of view)
- `operating-model.html`, `ai-readable.html`, `theming.html`, `ai-prototyping.html`: case studies
- `leading.html`: how I lead
- `styles.css`: all styles and design tokens (colours, type, spacing) at the top in `:root`
- `fonts/`: Atkinson Hyperlegible Next, self-hosted (licence in `fonts/OFL.txt`)
- `images/`: screenshots for the case studies. Figures are built in the page itself, in HTML where the text needs to stay readable on phones (scoring rubric, migration paths, adoption chart, citizen and worker comparison) and inline SVG otherwise. The diagram in `ai-readable.html` has a wide and a narrow SVG, so change both.

## Adding an image

If a case study needs a new image, mark its place with a grey `<div class="slot">` box, then replace it:

1. Save the image in `images/` with a short, lowercase name, such as `prioritization-framework.png`. Keep files under about 500 KB.
2. Replace the `<div class="slot">...</div>` inside that `<figure>` with:
   `<img class="shot" src="images/prioritization-framework.png" alt="Describe what the image shows">`
3. Keep or update the `<figcaption>`.

Never include real names, case details, SINs or internal screenshots that aren't public.

## Writing rules

- Plain language, sentence case, Canadian spelling.
- Every number must match the resume and the evidence Mark has supplied. Don't round up or invent metrics.
- A developer on the design system team built the MCP server. Mark set its direction and architecture. The team wrote the design system's skill files, including write-design-system-content. Never say Mark built the server or wrote those skills. Mark's migration strategy was the source material for the skill about the move to the updated design system (ds-evolution-reference); say that, not that he wrote the skill. The coded prototype method is where Mark's own hands-on work starts.
- WCAG 2.2 AA applies to the design system itself, not to the products that use it.
- No em dashes, no all-caps labels, no arrows after links.

## Every page

The header nav and footer are repeated in each HTML file. If you change one, change all six. Each page marks its own nav link with `aria-current="page"`.
