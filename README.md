# Storymap template (mapping track) for Digital Humanities & Data Management per i Beni Culturali (86145, B5079, 48693) 

This repo is the template for the mapping track for the Digital Humanities & Data Management per i Beni Culturali (86145, B5079, 48693) class, and one of three possible tracks students can choose for the 2026/27 final exam. 

## Overview

This template lets you tell a story by combining mapping and scrollytelling (stories that move up and down a web page). 

Each chapter/part of your story is controlled by one row in a table (`csv/Chapters.csv`). This is your data table, which you must combine with the data you have decided to extract from your objects of study. See [slides for lessons 05-08](https://github.com/laurentfintoni/dh-ravenna-26-27/tree/main/lessons) for more information. 

This template requires no Google account, no API key, or no additional code to be used. You can absolutely add things to it if you want, but you must figure it out yourself and document your choices. Lesson 11 will offer some ideas. This template is adapted from [*Hands-On Data Visualization*](https://handsondataviz.org/leaflet-storymaps-with-google-sheets.html), which includes various ways in which you can extend this template.

⚠️⚠️

The template is pre-loaded with a sample story about four monuments in Ravenna. **Replace it with your own**.

This README.md file will be copied with the template. You must **replace it with your own** before submitting your project! See the exam guidelines and slides for lessons 10-13. 

⚠️⚠️


## How to use this template

1. **Copy the template to your own GitHub account.** Click the green **Use this template** button, then **Create a new repository**. Give it the name you want (short, no spaces). Keep it **Public**.
2. **Publish it.** In your new repository: **Settings → Pages**. Under *Branch* choose **main**, then **Save**. After one or two minutes your map will be live at `https://YOUR-USERNAME.github.io/YOUR-REPO/`.
3. **Edit the settings.** Open `csv/Options.csv`, click the pencil, and change the title, subtitle, author names and repository link. Only edit the middle column (`Customize`). Click **Commit changes**.
4. **Add your chapters.** Replace the sample rows in `csv/Chapters.csv` with your own (see below). Commit, wait a minute, reload your map.

## Editing the chapters

`csv/Chapters.csv` is your final data table. One row is one chapter of the story, shown in order from top to bottom. 

The safest way to edit it:

1. Open `csv/Chapters.csv` on GitHub and click the download button.
2. Open it in a spreadsheet programme (LibreOffice Calc, Excel, Google Sheets).
3. Edit, then save or export as **CSV, UTF-8**, with the same file name: `Chapters.csv`.
4. On GitHub, open the `csv` folder, then **Add file → Upload files**, drop the file in, and **Commit changes**. It replaces the old one.

Small corrections can be made directly on GitHub. 

Remember that different programs read `.csv` files differently, if something is wrong after you edited and saved the most likely reason is that the formatting has changed. See lesson 06 for tips! 

**Do not rename the `.csv` files!** 

**Do not rename the column titles that are already in the `.csv` files either!** 

The map finds its data by these exact names. 

In `csv/Chapters.csv` there are an additional 4 columns at the end (`date, wikidata, source, rights`) which are example metadata columns. These can be renamed freely and you can add more columns if you want, based on your model. These will display on your story beneath the description. There is also an option to include them in the table but not display them (see below)

### Columns in `csv/Chapters.csv`

This is what each existing column 'does' and how you can use them. Remember every row of this table = one object (entity) in your story. 

| Column | What to write |
|---|---|
| `Chapter` | The chapter title. |
| `Media Link` | An image: either a web address ending in `.jpg` or `.png`, or a file you uploaded to the `media` folder, written as `media/my-image.jpg`. Leave blank for no image. |
| `Media Credit` | Who made the image, where it comes from, and its licence. |
| `Media Credit Link` | Web address of the image source. |
| `Description` | The text of the chapter. |
| `Zoom` | How close the map zooms: 13 is a whole town, 17 is a single building. ⚠️ The zoom value for the first line, the 'About' chapter, controls the default zoom when your site is first loaded! |
| `Marker` | `Numbered` (automatic), a number or letter of your choice, `Plain`, or `Hidden`. |
| `Marker Color` | `red`, `orange-dark`, `orange`, `yellow`, `blue-dark`, `blue`, `cyan`, `purple`, `violet`, `pink`, `green-dark`, `green`, `green-light`, `black`, `white`. |
| `Line` | Leave blank to connect this chapter's marker to the previous one. Write `no` to break the line here: the line stops at the previous marker and starts again from this one. Only used if `Connect Markers With Lines` is set to `yes` in `csv/Options.csv` (see "Lines between your markers" below). |
| `Location` | The name of the place, for your own reference. |
| `Latitude`, `Longitude` | The coordinates of the place, as decimal numbers with a point: `44.420556` and `12.196389`. |
| `Overlay`, `Overlay Transparency`, `GeoJSON Overlay`, `GeoJSON Feature Properties` | Optional and advanced: leave blank unless you feel comfortable using them. For a historical map in `Overlay`, see "Optional: use a historical map (georeferencing)" below. |

### Columns for your metadata

Any column that is not in the table above is a metadata column. The map shows it under the chapter's text, with the column name as its label, so these are the columns you can use/add to match your model and personal data table.

- **Add your own columns** after the existing ones, following your metadata model. They appear on the map automatically.
- **Name each column the way you want its label to read**, for example `Data` or `Fonte`. Underscores are shown as spaces and the first letter is capitalised, so `place_type` reads "Place type".
- **Empty cells are not shown**, so a chapter can leave a column blank.
- **To keep a column off the map**, start its name with `_`, for example `_notes`. Use this if you want to include the data but not display it.
- **Web addresses** (starting with `http://` or `https://`) are shown as links.

The template includes the following four extra columns, which you can keep, rename or delete:

| Column | What to write |
|---|---|
| `date` | The date or period of the object or place |
| `wikidata` | The Wikidata address of the place or object, for example `http://www.wikidata.org/entity/Q721817` |
| `source` | Where your information comes from |
| `rights` | The licence or rights statement for the image and text |

## Finding coordinates

- **From Wikidata.** As we saw in [lesson 08](https://github.com/laurentfintoni/dh-ravenna-26-27/tree/main/lessons/08), you can use OpenRefine to automatically populate coordinates. 
- **By hand.** On [openstreetmap.org](https://www.openstreetmap.org), right-click the place and choose **Show address**. The two numbers shown are latitude and longitude, in that order. You can also use GoogleMaps or Geonames, however note that the map itself uses OpenStreetMap for its layer so it is likely to give you the most accurate coordinates. 

The coordinates do not need to be 100% perfect, if your marker is a little off it's ok! 

## Your About page

Your map has a second page, **About this project**, linked under the title and in the credits line at the bottom of the map. Use it for your project documentation.

1. Open `about.md` and click the pencil.
2. **Keep the three lines between the dashes at the top** (`---`, `layout: page`, `title: ...`). You can change the text after `title:`.
3. Replace the sample sections with your own text, written in Markdown (as in lesson 03): `##` for a heading, `-` for a list, `[text](address)` for a link.
4. Click **Commit changes**, wait two minutes, then reload `https://YOUR-USERNAME.github.io/YOUR-REPO/about.html` while holding Shift.

⚠️ **Do not rename or move `about.md`, `_config.yml` or the `_layouts` folder.**

## If something goes wrong

| What you see | What to check |
|---|---|
| A message saying the map could not read `csv/Options.csv` | Both files must be inside the `csv` folder and be called exactly `Options.csv` and `Chapters.csv`. |
| The page loads but the map is grey or in the sea | A latitude or longitude is missing, swapped, or written with a comma instead of a point. |
| Text shows strange characters instead of accented letters | Save the file again as CSV with **UTF-8** encoding. |
| An image does not appear | The address in `Media Link` must end in `.jpg`, `.jpeg`, `.png` or `.gif`. For your own files, check the name matches exactly, including capital letters. |
| Your changes do not appear | Wait two minutes, then reload the page while holding Shift. Check for a green tick next to your last commit in GitHub. |
| A chapter is missing or columns look shifted | A row has too many or too few columns. Open the file in a spreadsheet and check the row> |

## Optional: Lines between your markers

The map draws a line from each marker to the next, in the order of your chapters. When the map opens, the whole route is shown as a faint dashed line; as you scroll, the part of the route you have already travelled becomes solid. Each part of the line takes the colour of the marker it leads to.

1. In `csv/Options.csv`, `Connect Markers With Lines` is set to `yes`. Set it to `no` to turn the lines off.
2. To break the line, for example between two separate routes, write `no` in the `Line` column of the chapter where the new route starts. In the sample, the line breaks before the Basilica of Sant'Apollinare Nuovo.

Markers set to `Hidden` and chapters without coordinates are skipped. Lines are straight: they do not follow roads or rivers.

## Optional: use a historical map (georeferencing)

You can lay a historical map over the background map, as we saw in [lesson 11](https://github.com/laurentfintoni/dh-ravenna-26-27/tree/main/lessons/11). The map must be georeferenced first. To do this you can use [Allmaps](https://allmaps.org/).

1. **Find a map available through IIIF.** Many libraries and archives offer one: look for the IIIF logo or a "IIIF manifest" link on the item's page. IIIF has a [list of resources](https://iiif.io/guides/finding_resources/). Many US institutions have historical maps of Italy.  
2. **Georeference it in [Allmaps Editor](https://editor.allmaps.org).** You need the IIIF manifest link. And then simply follow the instructions as we saw in the lesson. You draw a mask and at least three control points in different parts of it. Depending on the information already in the IIIF manifest, the Allmaps editor will be prepare the mask and points for you.  
3. **Copy your annotation link.** Allmaps saves your work as an annotation, at an address like `https://annotations.allmaps.org/maps/98c38c0b38b5c863`. 
4. ⚠️ **You must transform this link.** The annotation link alone does not work in your template. You must copy it at the end of this link `https://allmaps.xyz/{z}/{x}/{y}.png?url=`, like this:

   ```
   https://allmaps.xyz/{z}/{x}/{y}.png?url=https://annotations.allmaps.org/maps/98c38c0b38b5c863
   ```

5. **Paste the .xyz link in the `Overlay` column of every chapter** where the historical map should appear. The map shows only while that chapter is on screen; a chapter with an empty `Overlay` shows the modern background.
6. **Set the transparency.** The column `Overlay Transparency` controls how the two maps appear. A number between `0.1` (almost invisible) and `1` (fully visible, the default). Something like `0.7` lets the modern streets show through, which helps comparison.
7. **Credit the historical map** in your `source` and `rights` columns, including the institution holding it and its rights statement. You can also add this to your documentation. 
8. **Choose your zoom levels for your map.** The historical map only looks as good as its level of detail:
    - A map of a whole country or region (for example the 1849 map of Italy we saw in class) works when the map is zoomed out (`Zoom` around 6). Close up, at the level of a single building, it becomes blurry and has nothing to show.
    - A city plan (for example the 1881 plan of Milan we saw in class) can replace the modern map even close up (`Zoom` 15 to 17).
    - The historical map covers only its own area: outside it, you see the modern map.

| What you see | What to check |
|---|---|
| No historical map | The `Overlay` cell must start with `https://allmaps.xyz/` and contain `{z}/{x}/{y}`, not just the annotation link. Check the chapter is on screen and the map is zoomed to the area the historical map covers. |
| The historical map is in the wrong place or distorted | Go back to Allmaps Editor and check or add control points. Changes show in your map without editing the CSV. |

## Optional: a different background/modern map

The template uses the standard OpenStreetMap background, which needs no registration. If you prefer a lighter background (CARTO Positron):

1. Get your own free key at <https://carto.com/basemaps/apikey/>.
2. In `csv/Options.csv`, set `Basemap Tiles` to `CartoDB.Positron`.
3. Paste your key in the `Basemap Tiles API Key` row.

Use your own key, not someone else's. If the key stops working, the background shows "API KEY REQUIRED". In this case, set `Basemap Tiles` back to `OpenStreetMap.Mapnik` and clear the key.

## Don't forget! 

- Licenses for your materials. 
- All the prototype requirements in the [guidelines](https://github.com/laurentfintoni/dh-ravenna-26-27/blob/main/exam_guidelines.md). 

## Credits and licence

This template is adapted from [Leaflet Storymaps with Google Sheets](https://github.com/HandsOnDataViz/leaflet-storymaps-with-google-sheets) by Jack Dougherty and Ilya Ilyankou, described in [*Hands-On Data Visualization*](https://handsondataviz.org/leaflet-storymaps-with-google-sheets.html). The code is under the MIT licence (see `LICENSE`). Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/). Sample images are from Wikimedia Commons, credited in each chapter.

## GenAI Disclosure

This template was scaffolded and auto-generated with Claude Code (Fable 5.2 and Opus 5.5 models). Full documentation of the prompts, 'reasoning', and generated outputs are available on request (I do not automatically share those to avoid putting generated text back into the world). Code and copy for the template is always reviewed and, when needed for code and almost always for copy, proofread and edited by me. 