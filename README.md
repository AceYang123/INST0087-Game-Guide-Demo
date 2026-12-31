# INST0087 — Game Guide Website Demo

This repository contains the teacher's Game Guide Website demos for each lesson. Each numbered folder is a complete, independent snapshot of the project at the end of that lesson.

| Lesson | Demo source | Focus |
| --- | --- | --- |
| HTML Part I | [01-HTML-Part-1/index.html](01-HTML-Part-1/index.html) | HTML syntax, document structure, headings and paragraphs |
| HTML Part II | [02-HTML-Part-2/index.html](02-HTML-Part-2/index.html) | Semantic text, hyperlinks, local images and relative paths |
| HTML Part III | [Starter](03-HTML-Part-3/starter/index.html) · [Completed demo](03-HTML-Part-3/index.html) | Nested lists and a connected Gaming Tips page |
| HTML Part IV | [Starter](04-HTML-Part-4/starter/index.html) · [Completed demo](04-HTML-Part-4/index.html) | Game comparison table at the bottom of Games |
| CSS Part I | [Starter](05-CSS-Part-1/starter/index.html) · [Completed demo](05-CSS-Part-1/index.html) | External CSS, basic properties, grouping, class and contextual selectors |

## How to use a demo

Open the lesson's `index.html` in your browser, or use the GitHub Pages demo catalogue. You can also download the repository to inspect the files in your code editor.

The HTML Part I demo follows slide 121 of HTML Foundations — Part I: HTML Syntax & Document Structure. It contains the same headings, four paragraphs, and two game titles (Minecraft and Rocket League), with no CSS, images, links, or JavaScript.

The HTML Part II demo builds on Part I without changing the earlier snapshot. Open its [Home page](02-HTML-Part-2/index.html) and follow the link to [Games](02-HTML-Part-2/games.html). Each game has two descriptive paragraphs, one locally stored image with alt text and one official website link that opens in a new tab. The pages link back to each other. There is no CSS or JavaScript yet.

The two local JPEG images are original illustrative toy-diorama photographs generated for teaching; they are not official game screenshots or promotional assets.

From HTML Part III onward, the examples use the student's chosen games, 金铲铲之战 and 三角洲行动. Part I and Part II remain unchanged as historical snapshots. Begin with the [Part III starter](03-HTML-Part-3/starter/index.html), which retains the two-page structure and updates the game information and local illustrative images. Build the [completed Part III demo](03-HTML-Part-3/index.html) by creating `tips.html`, adding nested unordered and ordered lists, and connecting the three pages. The game information and tips are illustrative teaching examples, not an authoritative strategy guide. The two new images are original teaching illustrations, not official screenshots or promotional artwork. No CSS or JavaScript is used.

HTML Part IV starts with the three-page Part III snapshot. In the [completed Part IV demo](04-HTML-Part-4/games.html), the Games page ends with a Game Comparison heading and a four-column table (one header row and two game rows). Difficulty is an example personal rating. The existing ordinary links from Part III are preserved. A shared navigation bar will be introduced later with semantic page structure in Accessibility. No new web page, CSS or JavaScript is introduced.

## CSS Part I — guided practice and project

The [starter](05-CSS-Part-1/starter/index.html) is an unchanged copy of the completed HTML Part IV website. It has all three HTML files and the local images, but no CSS file or stylesheet links. Work in a copy of the website folder.

Follow Section 5 (slides 130–153):

1. Create `css/styles.css` beside the `images/` folder.
2. Add `<link rel="stylesheet" href="css/styles.css">` to the head of each HTML file.
3. Set the body background to `lightyellow` for the first test, then change it to `whitesmoke`.
4. Use `h1, h2, h3` to set the heading colour to `midnightblue`, font family to `sans-serif`, and font weight to `bold`.
5. Add the same `featured` class to Carry, Helmet, Check items and Check gear in `tips.html`; use `.featured` to set their font weight to `bold`.
6. Use `ol li` to set the ordered-list steps to italic.
7. For the independent task, set the colour of paragraphs to `darkslategray`.
8. For the project homework, add `sans-serif` to all paragraphs; use `li, td, caption` to set `darkslategray` text and `sans-serif` font. Use `a` to set `teal` text, `sans-serif` font, and `bold` font weight. Use `th` to set a `midnightblue` background, `white` text, `sans-serif` font, and `bold` font weight. Check the existing links, images, lists and comparison table. Retain all four featured items and six italic ordered-list steps. Slide 153 shows the expected final appearance.

The [completed demo](05-CSS-Part-1/index.html) shows the result after the independent task and project homework. It uses only one [external stylesheet](05-CSS-Part-1/css/styles.css). The original HTML content, list hierarchy, images and table are preserved; no new webpage, navigation bar, JavaScript or CSS Part II styling is introduced.

Use each teacher demo as a reference for your own project. Keep your own chosen games and write your own content. Later lessons will be added as separate snapshots; earlier versions will remain unchanged.

## CSS Part II — proposed project demo

Start with the [Part II starter](06-CSS-Part-2/starter/index.html), an exact copy of the completed Part I website. The [completed demo](06-CSS-Part-2/index.html) retains all three HTML pages and images. Refactor shared text properties into `body`, retain specific heading and link rules, use hexadecimal colours and relative heading font sizes, and provide a font fallback. Highlight featured tips in gold and use contrasting table cell backgrounds. Practise specificity and background images separately; a background image is not required in the final design. Check the stylesheet with the W3C CSS Validator. No layout properties or JavaScript are added. This demo is the proposed visual target for the forthcoming lesson.
