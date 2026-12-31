# INST0087 — Game Guide Website Demo

This repository contains the teacher's Game Guide Website demos for each lesson. Each numbered folder is a complete, independent snapshot of the project at the end of that lesson.

| Lesson | Demo source | Focus |
| --- | --- | --- |
| HTML Part I | [01-HTML-Part-1/index.html](01-HTML-Part-1/index.html) | HTML syntax, document structure, headings and paragraphs |
| HTML Part II | [02-HTML-Part-2/index.html](02-HTML-Part-2/index.html) | Semantic text, hyperlinks, local images and relative paths |
| HTML Part III | [Starter](03-HTML-Part-3/starter/index.html) · [Completed demo](03-HTML-Part-3/index.html) | Nested lists and a connected Gaming Tips page |
| HTML Part IV | [Starter](04-HTML-Part-4/starter/index.html) · [Completed demo](04-HTML-Part-4/index.html) | Game comparison table at the bottom of Games |
| CSS Part I | [Starter](05-CSS-Part-1/starter/index.html) · [Completed demo](05-CSS-Part-1/index.html) | External CSS, basic properties, grouping and basic selectors |
| CSS Part II | [Starter](06-CSS-Part-2/starter/index.html) · [Completed demo](06-CSS-Part-2/index.html) | Compound and contextual selectors, cascade, units, colours, fonts and validation |

## How to use a demo

Open the lesson's `index.html` in your browser, or use the GitHub Pages demo catalogue. You can also download the repository to inspect the files in your code editor.

The HTML Part I demo follows slide 121 of HTML Foundations — Part I: HTML Syntax & Document Structure. It contains the same headings, four paragraphs, and two game titles (Minecraft and Rocket League), with no CSS, images, links, or JavaScript.

The HTML Part II demo builds on Part I without changing the earlier snapshot. Open its [Home page](02-HTML-Part-2/index.html) and follow the link to [Games](02-HTML-Part-2/games.html). Each game has two descriptive paragraphs, one locally stored image with alt text and one official website link that opens in a new tab. The pages link back to each other. There is no CSS or JavaScript yet.

The two local JPEG images are original illustrative toy-diorama photographs generated for teaching; they are not official game screenshots or promotional assets.

From HTML Part III onward, the examples use the student's chosen games, 金铲铲之战 and 三角洲行动. Part I and Part II remain unchanged as historical snapshots. Begin with the [Part III starter](03-HTML-Part-3/starter/index.html), which retains the two-page structure and updates the game information and local illustrative images. Build the [completed Part III demo](03-HTML-Part-3/index.html) by creating `tips.html`, adding nested unordered and ordered lists, and connecting the three pages. The game information and tips are illustrative teaching examples, not an authoritative strategy guide. The two new images are original teaching illustrations, not official screenshots or promotional artwork. No CSS or JavaScript is used.

HTML Part IV starts with the three-page Part III snapshot. In the [completed Part IV demo](04-HTML-Part-4/games.html), the Games page ends with a Game Comparison heading and a four-column table (one header row and two game rows). Difficulty is an example personal rating. The existing ordinary links from Part III are preserved. A shared navigation bar will be introduced later with semantic page structure in Accessibility. No new web page, CSS or JavaScript is introduced.

## CSS Part I — guided practice and project

The [starter](05-CSS-Part-1/starter/index.html) is an unchanged copy of the completed HTML Part IV website. It has all three HTML files and the local images, but no CSS file or stylesheet links. Work in a copy of the website folder.

Follow the guided practice section:

1. Create `css/styles.css` beside the `images/` folder.
2. Add `<link rel="stylesheet" href="css/styles.css">` to the head of each HTML file.
3. Set the body background to the supplied dark blue-grey colour value `#19232f`.
4. Use `h1, h2, h3` to set the shared heading font and weight. Use separate rules to give the main heading near-white text and the secondary headings a softly tinted white.
5. Add the same `featured` class to Carry, Helmet, Check items and Check gear in `tips.html`; use `.featured` to set their font weight to `bold`.
6. Use basic selectors and grouped selectors to give paragraphs, list items, table data and captions light text; give links light blue text (`lightskyblue`) and table headers a lighter blue-grey background. Use the supplied colour values directly; the meaning and construction of hexadecimal colours will be taught in Part II. Copy the teacher-provided spacing and layout block at the end of the stylesheet without modifying it. Its properties will be studied later.
7. Check the existing links, images, lists and comparison table. Do not style individual ordered-list steps yet; contextual selectors are introduced in Part II.

The [completed demo](05-CSS-Part-1/index.html) establishes a restrained dark blue-grey gaming theme. It uses only one [external stylesheet](05-CSS-Part-1/css/styles.css). The original HTML content, list hierarchy, images and table are preserved; no new webpage, navigation bar, JavaScript or contextual selectors are introduced.

Use each teacher demo as a reference for your own project. Keep your own chosen games and write your own content. Later lessons will be added as separate snapshots; earlier versions will remain unchanged.

## CSS Part II — refine the same design

Start with the [Part II starter](06-CSS-Part-2/starter/index.html), an exact copy of the completed Part I website. The [completed demo](06-CSS-Part-2/index.html) retains all three HTML pages and images. Preserve the exact dark blue-grey background, soft light text and ice-blue links established in Part I. Use contextual selectors to italicise ordered-list steps. Refactor repeated text properties into `body` using inheritance, explain hexadecimal colour values and other colour formats, introduce relative heading font sizes and a font fallback, highlight featured tips with muted light blue, and refine table cell backgrounds. Practise specificity and background images separately; a background image is not required in the final design. Check the stylesheet with the W3C CSS Validator. The same teacher-provided spacing and layout block is retained without changes. No additional layout properties or JavaScript are taught.
