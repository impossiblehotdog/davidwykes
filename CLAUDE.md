# David Wykes portfolio site

Portfolio for David Wykes (industrial designer, most recently VP of Design at Starbucks), built by Claude with Gina, his fiancée. The goal is to get David hired as a VP or Chief Design Officer at a company that makes well-made things that last. Gina usually asks for the changes.

## Files

- `index.html` holds the whole site: styles, layout and script, with no build step. Views are switched by the URL hash (`#work`, `#about`, `#contact`, `#p-<project id>`, `#timeline`).
- `projects.js` holds every project's title, client, role, year, awards, filter tags, write-up and film links, one entry per line. The comment at the top explains each key. Most content edits happen here.
- `img/<project id>/00.jpg, 01.jpg ...` hold the gallery pictures in order. 00 is the lead picture. JPEGs are about 1200px wide.
- `img/home/NN.jpg` are the cover pictures used on the home page and in the list. A project's `cv` points at one of them.
- `img/about/00.jpg` is David's headshot.

All content and pictures were copied from his old Squarespace site (davidwykes.com) in December 2026. The confidential Excelsior project was password-locked there, so it has no pictures and shows a request-access page.

## Preview, then publish

There's a private preview of the site that Gina looks at in claude.ai. It's the artifact "David Wykes portfolio", slug `42d8eddc-5d5d-4ef5-b3e6-30c433dbfa47` (https://claude.ai/artifact/9FmUQ7sBiwDen9YoopgoTc).

1. Make the change in this repository's files.
2. Republish the changed files to the preview artifact with the artifact publish-from-files tool. Use the same paths (`index.html`, `projects.js`, `img/...`) and patch mode, and get the current version from get_artifact first. Gina sometimes edits the preview from inside the artifact, so read it again before overwriting `index.html` and carry over any edit she made there.
3. Check the page at phone (390px) and desktop (1280px) widths with Playwright before telling Gina it's done.
4. Commit and push to `main` only when Gina says to publish or push. `main` is what GitHub Pages serves.

To add a project, put its pictures in `img/<new id>/` as 00.jpg, 01.jpg and so on. Add an entry to `projects.js` with `g` set to each picture's [width, height] and `cv` set to the cover. Give it a year if known, plus filter tags.

## Design decisions so far

- The look takes its cue from atlason.com: white background, black text, grey for anything secondary, Inter Tight (a stand-in for Neue Haas Grotesk), lots of white space and no accent colour. The site stays light even when a visitor's device is in dark mode.
- On the home page, the name "David Wykes" appears at a modest size and shrinks into the header as you scroll. His square headshot sits in line with the 30-second pitch (Gina's copy). Under the pitch come three "how I work" sections, Creativity, Culture and Collaboration, each a heading beside its copy. Creativity has a row of five pictures borrowed from project galleries (Research, Workshops, Sketches, Prototypes, Renderings) until David supplies his own. Below those, "Work samples" replaced the featured row in December 2026: five carousels (Things, Places, Brands, Strategies, Interactions, David's groups) set by `window.SAMPLES` at the end of projects.js. Each shows one picture at a time and crossfades every few seconds. Clicking a carousel pauses it, and the caption links to the project. The `f` keys in projects.js are no longer used. Still to confirm with David: "Espresso Bar" (shown as the Oviso store picture), "53?", "Coffeehouse Code" (Green Thread stands in, since no project has that name) and which Starbucks interaction he meant (Clover Vertica touch controls stand in).
- Under the featured row, "Projects" is a single list running newest first, with year, title, client in grey and role. It has no grouping headings. Filters are All, Products, Equipment, Fixtures, Furniture, Spaces and Strategy (David's categories). Brand identity and digital work is tagged Strategy. A project without a year shows a dash and sits at the end. Estimated years show "c.".
- Motion: covers reveal on scroll, clicking a cover grows it into the project page, the timeline hover picture follows the cursor, and the list crossfades when filters change. All of it is off when the visitor's device asks for reduced motion.
- The About page opens straight on his photo and bio (no big heading), then his industrial design background, BA in Industrial Design from Northumbria University, clients and awards.
- The Now page was removed in December 2026; David may add it back later. The Pick Up Fixture project was removed at his request.
- The site is live, so it carries no draft notes. Projects without a write-up just show their pictures.
- Leave the repository with no license, so David's work stays all rights reserved.

## Still open

- Years for Hand Held Devices, Zune Accessories and Panasonic PMP. The years for the Intel All-In-One PC (c. 2008) and Zune Gen 2 Customization (c. 2007) are Claude's estimates for David to confirm.
- Write-ups are missing for Mastrena III, B3, Hand Held Devices, Zune Accessories, Zune Gen 2 Customization and Panasonic PMP.
- Starbucks write-ups still say "we" and "our", and the Reusable Cup page reads as still in development.
- The contact and request-access forms don't send anything yet; after submitting they ask people to email dhwykes@gmail.com. They need a form service such as Formspree.
- There's no real password lock for confidential work on a static site. The plan is for people to request access and David emails a private link.
- Ideas Gina liked but hasn't asked for yet: consistent cover photography, process-first project pages, a licensed typeface or wordmark, a link-preview image for LinkedIn and Slack, short silent video loops on covers, and a matching CV PDF.
- GitHub Pages and the davidwykes.com custom domain are set up by Gina in the repository settings.

## Writing style for any copy

Gina's rules: plain, concrete language. Don't use words like leverage, foster, seamless, empower, unlock or harness. Avoid dramatic phrasing and heavy use of em dashes, and don't open with "Here's the thing", "Let's dive in", "That said", "At its core" or "It's worth noting". No sentences starting with "And", no three-item lists by habit, no one-sentence emphasis paragraphs, and keep bold, headers and bullets to a minimum. Copy taken from David's old site should keep his wording except for obvious typos.
