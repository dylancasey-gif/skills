# Circle Google Slides Deck Generator

Generate a Google Apps Script (`.gs`) file that builds a Google Slides presentation.

## Inputs

The user will provide:
- A briefing document or content for the slides
- Optionally, a brand kit override (default: Circle brand kit)
- Optionally, business intelligence context or design preferences

## Instructions

1. **Read the briefing content** provided by the user. Identify logical slide breaks, key messages, and data points.

2. **Use the Circle brand kit** unless the user specifies a different brand. Key tokens:
   - Content slide background: White `#FFFFFF`
   - Dark slide background: Licorice 700 `#29233B`
   - Primary text: Licorice 700 `#29233B`
   - Accent: Jelly 400 `#8656EF`
   - Secondary accent: Gumdrop 300 `#1AA3FF`
   - Success: Apple 300 `#1ED67D`
   - Muted text: Licorice 300 `#8A849C`
   - Card fill: Jelly 50 `#F6F2FF` (primary), Gumdrop 50 `#F1F8FF` (blue), Apple 50 `#EDFBF3` (green)
   - Borders: Licorice 75 `#E1DFE8` (used sparingly)
   - Font: **Poppins** (free Google Font; SemiBold for headlines, Regular for body)

3. **Generate a complete `.gs` file** following these critical rules:
   - Use **explicit positional parameters** in all helper functions. NEVER pass option objects.
   - Do NOT use `insertImage(url)` with external URLs. Use text labels or `UrlFetchApp.fetch(url).getBlob()`.
   - Call `deck.saveAndClose()` in the standalone `createNewDeck()` path.
   - Wrap main entry in try/catch with `SlidesApp.getUi().alert(err.message + ' (line ' + err.lineNumber + ')')`.
   - All positioning in points (720x405 slide, 72pt = 1 inch).
   - No unicode escape sequences; use literal characters.
   - Use `SlidesApp.PredefinedLayout.BLANK` for all slides.
   - Font weight via `.setBold(true/false)` only.
   - Cards use `#F6F2FF` (Jelly 50) fill, NO borders, NO accent bars.
   - Two-part headline with pipe: bold headline + ` | qualifier` in muted color.
   - Footer: "CIRCLE" wordmark + page number at bottom-right only. No top header bars.
   - Draw arrows BEFORE cards for correct z-order.

4. **Follow this script structure:**
   ```
   onOpen()                  -> Custom menu
   addSlidesToActive()       -> Entry from menu; active presentation
   createNewDeck()           -> Standalone; creates new, saveAndClose
   buildCover(deck) ...      -> One function per slide
   _slide(deck, bg, title, pageNum)
   _footer(sl, pageNum)
   _callout(sl, l, t, w, h, str)
   _calloutDark(sl, l, t, w, h, str)
   _bullets(sl, l, t, w, h, items, clr, sz)
   _txt(sl, str, l, t, w, h, sz, clr, bold, align)
   _rect(sl, l, t, w, h, clr)
   _arrow(sl, x1, y1, x2, y2, clr, wt)
   _line(sl, x1, y1, x2, y2, clr, wt)
   _icon(sl, cx, cy, r, bgClr, letter, txtClr)
   _stat(sl, num, label, cx, cy, numClr)
   ```

5. **Write the `.gs` file** to the current working directory with a descriptive filename (e.g., `circle-<topic>-slides.gs`).

6. **Tell the user** how to use it:
   - Open a new Google Slides presentation
   - Go to Extensions > Apps Script
   - Paste the contents of the `.gs` file
   - Save, reload the presentation
   - Run from the custom menu that appears
