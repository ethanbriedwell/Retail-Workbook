# Voice of the Guest · Retail — Report Guide

**File:** [`retail-voice-of-guest.html`](retail-voice-of-guest.html). A single self-contained file (logos embedded). Open it in a current Chrome, Edge, Safari or Firefox.

Choctaw Nation of Oklahoma | Division of Commerce – Retail

It builds a two-page (front and back, US Letter portrait) guest experience report for every location, each region and the whole division from the monthly Retail Numbers Feed workbook. Add the month's Medallia guest feedback pull and the back page also summarizes what guests wrote.

## Each month

1. **Import files**: drop the `.xlsx` files on the page or use *Import files*. Files are read in the browser; nothing is uploaded. Importing again replaces the data and keeps typed text and settings.
   - **Guest feedback (optional):** add the Medallia guest feedback pull (e.g. `Sample Guest Feedback Pull.xlsx`) in either of two ways:
     - select or drop it together with the numbers workbook (either order, or one after the other; a pull imported first waits for the workbook), or
     - paste it into the numbers workbook as its own sheet (any name, such as `NOV FEEDBACK`). It is recognized by its *Response Date* heading.
   - Feedback for months that aren't in the workbook's fiscal year is skipped and listed in the import notes.
2. **Location** and **Month**: pick All Retail Locations, a region, or one location. Months without rows in the workbook are disabled.
3. **Edit** (optional): set *Prepared by*, the OpWalk and Choctaw Language Utilization goals, and replace any automated text for that location and month. Blank boxes use the automated text. The fit badges turn red if typed text pushes a page past one sheet.
4. **Share**:
   - **Print / Save PDF** gives the two pages for the selected location.
   - **Save a copy to share** downloads this page with the data inside it. Leaders open that one file and choose their own location; they don't need the workbook.
5. **Data tables** shows everything that was read (monthly results, OpWalk log, guest comments, goals) and the import notes.

## What the workbook needs

| Block | Where | Columns |
|---|---|---|
| Goals | A sheet with "Goals" in its name (e.g. `FY27GOALS`) | Location, prior-FY goal, Oct–Sep prior-FY Retail NPS, prior-FY result, new FY goal. Rows for Overall, South, Central, North and each location. |
| Medallia | Each month sheet (`OCT` … `SEP`) | Unit, # of records, Retail NPS, five driver scores |
| Choctaw Language Utilization | Each month sheet | Location, Observations, Language Frequency |
| Retail OpWalks | Each month sheet | Date, Score-Percent, Location (one row per walk) |

| Guest feedback (optional) | Its own file, or any sheet in the workbook | Response Date, Location (or Unit), Survey Type, the five 0–10 driver ratings, "Find everything…?", the item not available, reasons for your score / comment |

Blocks are found by their column headings, so columns can move. Location names are matched after dropping "Travel Plaza" / "Country Market"; the three Mercantile spellings are treated as one location.

## Calculations

| Measure | Rule |
|---|---|
| Retail NPS (roll-ups, quarters, FYTD) | Weighted by responses: Σ(NPS × responses) ÷ Σ responses. Equal to pooling promoters and detractors. |
| Drivers (roll-ups, FYTD) | Weighted by that location-month's Retail NPS responses |
| Choctaw Language Utilization | Σ language used ÷ Σ observed interactions × 100 |
| OpWalk Score | Average of every walk in scope |
| vs. prior month | Month − previous month. October compares Retail NPS with the prior fiscal year's September from the goals sheet. |
| vs. same month last FY | Retail NPS only, from the goals sheet's monthly columns |
| Prior-FY quarter value | Simple average of the prior-FY monthly values for the months reported so far (no response counts are available) |
| Status | Month compared with goal at one decimal: above (green), at (gold), below (red). Always labeled in text. |
| Low sample | Fewer than 30 responses |

**Driver scores** from Medallia are net scores (% rating 9–10 minus % rating 0–6), so they read like Retail NPS, not like an average rating.

**Goals:** Retail NPS goals come from the workbook. OpWalk (95.0%, the Retail brand goal) and Choctaw Language Utilization (75.0%) are defaults set in *Edit* because the workbook doesn't carry them.

## Automated text

| Section | Rule |
|---|---|
| Strongest driver / Watch area | Highest and lowest driver score for the month |
| Key Positive Trends | Up to three: Retail NPS at or above goal, top location (roll-ups), strongest driver, language and OpWalk at or above goal |
| Key Improvement Opportunities | Up to three: Retail NPS below goal, lowest driver (with the three lowest locations on roll-ups), locations furthest below goal, language or OpWalk below goal, low sample |
| Focus for the Next 30 Days | The 30-day action plan for the lowest driver, same wording as `retail-guest-experience.html`. Labeled **Priority** when that driver also fell vs. last month, otherwise **Focus**. |

| Focus · In guests' words | When feedback is loaded, one verbatim comment from a guest who rated the focus driver 0–6 and wrote about that topic. Left out if no comment matches. |

Regions follow the Retail Guest Experience dashboard.

## Guest Comments (back page, section 6)

Shown only when guest feedback is loaded. It is rule-based and runs offline in the browser; no comments are sent to an AI service.

| Part | Rule |
|---|---|
| Responses | Retail surveys for the selected location (or roll-up) and month. *Choctaw Listens* responses are left out by default because some are about the hotel or restaurant; tick *Include Choctaw Listens responses* in **Edit** to count them. Counts that differ from Medallia's # of records are listed in the import notes. |
| Tone | From the guest's own average rating, adjusted by wording: about 9–10 positive, 0–6 negative, otherwise mixed. A complaint outweighs praise in the same comment. |
| Themes | Each sentence is matched to: team member service, speed and checkout, store cleanliness, restrooms, food and deli, product availability, coffee and fountain drinks, fuel and pumps, prices and rewards, food service hours, Choctaw language and culture. A theme counts as praised or raised from that sentence's wording and the guest's rating. |
| Summary | Responses and tone split, the top two praised and raised themes, the location with the most negative comments (roll-ups), how many guests rated the watch-area driver 0–6, how many couldn't find everything, and Choctaw language or heritage mentions. Can be replaced in **Edit** (*Guest Comments summary*). |
| Quotes | Verbatim; no quote appears twice on a page. Comments with profanity, or that read as staff describing their own job, are skipped. |
| Couldn't find / Named | Items guests said they couldn't find, and first names from positive comments (e.g. "cashier Stewart"). **Verify names before recognizing anyone**; spelling and identity are not checked. |
| Fit | If the back page would run past one sheet, it drops quotes, then the foot chips, then the theme lists, keeping the summary. Division and region reports usually show themes without quotes. |

The *Guest comments* data table lists every response with its ratings, themes (+ praised / − raised) and comment, so the automated reading can be checked. Boswell, Clayton and Coalgate Country Markets have OpWalk and language results only.

## Brand

Commerce–Retail palette and Gill Sans (falls back to Calibri or Arial), Choctaw Travel Plaza wordmark, diamond band, and the Operational Excellence lockup in the footer. Back-page sections are numbered in order (Guest Comments takes number 6 when present). Strategic Alignment tags: Best in Class · Service Excellence; Culture and Sovereignty · Cultural Heritage and Language. Internal report; outward-facing use needs Marketing & Communications approval.
