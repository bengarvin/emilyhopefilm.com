# emilyhopefilm.com

The website for *Emily Hope*, a documentary by Ben Garvin and Lindsey Seavert (Tiny Window Pictures).

It is a plain static site: HTML files, one CSS file, and images. No frameworks, no build step, no database. GitHub Pages publishes whatever is in this repository about a minute after any change.

## How to make a change

**On github.com (no software needed):** open the file, click the pencil icon, edit, then click "Commit changes." The live site updates in about a minute.

**With an AI assistant (Claude, ChatGPT/Codex, etc.):** connect it to this GitHub repository and describe the change in plain English, e.g. "Add a screening on March 7, 2027 at 7 pm at the Riverview Theater in Minneapolis, tickets at [link]." Point it to this README first.

## Where things are

| Page | File |
|---|---|
| Home | `index.html` |
| The Film (synopsis, opening scene, statement, filmmakers, credits) | `film/index.html` |
| Screenings | `screenings/index.html` |
| Press & Festivals (loglines, specs, stills, contacts) | `press/index.html` |
| Give (donation page, linked from the QR code and the Give bar on every page) | `give/index.html` |
| Support | `support/index.html` |
| Page-not-found | `404.html` |
| All colors, fonts and spacing | `css/style.css` (colors are at the top) |
| Web-sized photos | `img/stills/` (each in 800, 1600 and 2400 px wide) |
| Event photos | `img/events/` |
| Headshots | `img/people/` |
| Full-resolution press photos | `press/stills/` |
| Press photo zip | `press/emily-hope-press-stills.zip` |

The header and footer are repeated in every page. If you change a link, an email address or the footer text, change it in every HTML file.

## Common tasks

**Add a screening.** In `screenings/index.html`, find the comment that starts `TO ADD A SCREENING`. Copy the block between `START` and `END`, paste it inside `<ul class="screenings">`, and edit the date, event, venue and link. Delete the "No public screenings are scheduled yet" item once there is a real screening. Soonest first.

**Add a festival selection or award.** In `screenings/index.html`, find the `FESTIVAL LAURELS` comment, remove the `<!--` and `-->` around it, and edit.

**Update specs (running time, aspect ratio, sound).** `press/index.html`, the table under "Specifications." Copy a `<tr>` row to add one.

**Change a photo caption.** Captions appear in `<figcaption>` tags. The same caption may appear on the Press page and on another page; search all files for the old text.

**Add or replace a photo.** Save three copies, 800, 1600 and 2400 pixels wide, in `img/stills/` using the naming pattern already there, and update the `<img>` tag. Add the original to `press/stills/` if it should be downloadable. Never alter photographs beyond resizing and cropping.

**Update the budget lines.** In `give/index.html`, find the `FUNDING NEEDS` comment. The page shows budget lines only, with no goal, raised or to-go figures, and the amounts match the Emily Hope one-sheet PDF. Online gifts go to FilmNorth's form for this project; checks and donor-advised fund gifts go to FilmNorth (EIN 41-1594894) with the working title "Will She Remember Me?" noted.

**Email signup.** The "Stay in touch" form on the Home, Screenings and Support pages sends addresses to Kit (kit.com), form "Emily Hope updates" (ID 10171319). Kit emails a confirmation link, then sends people to `thanks/` and `thanks/confirmed/`. Subscribers and broadcasts are managed in Kit, not here.

## Rules for editors (people and AI)

- **Always start from the current files in this repository.** Never upload a page from a saved or older copy: it silently erases changes made since. AI assistants should read the file from GitHub right before editing it, and only one person or assistant should edit at a time.

- Keep it simple: no animation, carousels, pop-ups or trackers. The film is quiet; the site should be too.
- Every page keeps exactly one `<h1>`, a unique `<title>` and a unique `<meta name="description">`.
- Every image needs meaningful `alt` text.
- Photographs are journalism: resize or crop only. No retouching and no AI-generated or AI-altered images, ever.
- Use relative links (`../press/`), not `/press/`, except in `404.html`.
- When adding or removing a page, update `sitemap.xml`.
- Names: Emily Hope Hofher (always "Hofher") on first reference, then Emily. Her husband is Rob Raub; her daughter is Ruby. Director: Lindsey Seavert (not Seavert Harrison).
- Cathy Wurzer: describe her as an MPR host and founder of End in Mind. Link only to End in Mind (https://www.endinmindproject.org/); never link MPR or imply MPR is involved.
- Past screenings were work-in-progress (rough cut) previews, never premieres. Keep "world premiere available" accurate for festivals.
- Event photos from the September 2025 fundraiser are by Cory Ryan (https://www.ctryan.com/); always credit him.

## Analytics

- Google Analytics 4, measurement ID `G-E8V0E00K4C` (property "emilyhopefilm.com" in Ben's Google Analytics account). The tag is in the `<head>` of every HTML page; keep it when adding pages.
- Google Search Console: domain property emilyhopefilm.com, sitemap submitted.

## Hosting

- Hosted free on GitHub Pages from the `main` branch.
- Domain `emilyhopefilm.com` is registered at GoDaddy; its DNS points to GitHub Pages.
- Donations go through fiscal sponsor FilmNorth: https://filmnorth.org/fiscally-sponsored-projects/emily-hope/
- Festival submissions: https://filmfreeway.com/projects/4390738
