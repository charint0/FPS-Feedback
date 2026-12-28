# 📸 FPS—Feedback & Issue Tracker

Welcome to the feedback repository for **FPS**, a high-performance Windows desktop application for culling and inspecting RAW images (including Foveon X3F files).

This repository is dedicated to tracking **bug reports**, **feature requests**, and **performance feedback**.

---

## About FPS

FPS is a fast Windows desktop app for culling and reviewing photos,
built for Sigma Foveon shooters who find Sigma Photo Pro too slow.

- Native X3F decoding (SD9/SD10 through Merrill and Quattro)
- DNG, CR2, CR3, ARW, JPEG, NEF, PEF and TIFF support
- Instant preview, smooth zoom & pan, 100% inspection
- 0–5 star ratings, reject flag, rating filters
- EXIF panel and live histogram
- JPEG and 16-bit TIFF export with exposure, contrast, clarity, saturation and noise reduction
- Stacking select two or more photos (or open an X3I file) and choose File → Stack / HDR Merge

![FPS main window](docs/step1-open-folder.png)

**Requirements:** Windows 10/11 (64-bit)

 ## Socials: 
 
https://www.youtube.com/@FastPhotoSorter

## 📢 Current Release v3.0.0

### New
- **AI Denoise** (Develop & Export, Detail tab). A neural network trained on Foveon raw data cleans high-ISO noise and color blotches before the photo is developed. For Merrill cameras and the SD14 from ISO 200, and dp Quattro cameras from ISO 400. It runs on the graphics card when possible, otherwise on the CPU, and takes a few seconds per photo. Your photos never leave your computer. Not used for DNG and stacking.
- **Light Depth** (Depth tab, also in the stacking window). Light one distance of the scene and darken the rest, using a depth map computed from the photo. Drag the band on the map, or click the map to light that distance; Amount, Softness and Warmth do the rest. Show mask shows the lit area in orange; hold D to see the mask alone.
- **Interactive histogram**, as in Camera Raw. Drag left or right on the histogram to change Blacks, Shadows, Exposure, Highlights or Whites; the top third changes Contrast. The photo follows the mouse. Hold Shift for fine steps, double-click to reset.
- **Shadows, Whites and Blacks sliders**, next to Exposure, Contrast, Highlights and Fill Light. All of them are remembered for each photo.
- **Batch Stack** (File → Batch Stack…). Merges every X3I and every bracketed series of a shoot in one go. FPS finds the brackets from capture time and exposure; you can join, split or skip them before you start.
- **Better resizing on export**. Choose a long edge in pixels or a percentage, with adjustable sharpness, based on the C3C Image Size algorithm. For TIFF and JPEG.
- **Filter panel**. Stars, color labels and RAW filters are now in a panel you can drag anywhere, also in the grid.
- **FPS can start in the grid** (Preferences → General; on by default).
- **Highlight and shadow warning (J) in the stacking window**.
- 
### Improved
- **SD14: colors**, highlights and skin tones closer to Sigma Photo Pro, with smoother skies near blown areas.
- **DP Merrill**: richer reds and dark colors, cleaner shadows with fewer dark specks.
- **First-generation DP cameras**: color casts corrected on DP1 and DP1s.
- **dp Quattro**: no more green tint in the shadows at ISO 800–3200. sd Quattro H: less color cast in high-ISO shadows.
- The normal view now uses the color mode set in the camera and the Texture setting, so browsing looks like the developed photo.
- Develop & Export opens in the right column, under the histogram, which now also shows ISO, focal length, aperture and shutter speed.
- Sigma Photo Pro is offered in Open in only for X3F and X3I files.
- 
### Fixed
- Clicking another thumbnail with the Develop panel open could leave a low-resolution photo on screen.
- Clicking the thumbnail of the photo already on screen cleared the histogram.
- The EXIF panel kept the name of the last photo when a filter hid every photo.

## Release 2.7.0

### New
- **Select several photos** in the strip and the grid: Ctrl/Shift+click, Shift+arrows, Ctrl+A. Stars, labels and reject apply to all of them.
- **Sort** by file name, capture date, modified date, rating, color label, camera, lens or file type, ascending or descending.
- **Move or copy photos** to another folder: press M (Shift+M to copy) or drag them onto the folder tree. RAW, JPEG and .xmp of a shot move together, stars and adjustments follow them, and nothing is ever overwritten. Ctrl+Z undoes the last move.
- **IPTC Info** (Ctrl+Shift+I): view and edit title, caption, keywords and the other IPTC fields of one photo or of many at once.
- **Second screen** (F2): the current photo full screen on a second monitor, at full resolution, while you work in the grid.
New Folder from the folder tree, and photo counts that stay up to date after moving.

### Improved
- File names sort like in Windows Explorer (IMG_9 before IMG_10).
- Stacking: noise reduction set automatically from the number of merged frames.
- SD14 and SD15: smoother transition to blown highlights, and sunset colors keep their hue.

### Changed
- The star filter no longer re-orders photos by rating; the order now comes from Sort By (choose Rating, descending, for the old order).

## Release 2.6.1

### Improved
- **Import from folders** on your disk. File → Import Photos… also reorganizes an existing archive into dated folders with consistent names. Stars, labels, rotation and develop adjustments now follow the copies.
- Real capture dates for X3F files. Import reads the capture date of X3F and X3I files without a JPEG twin, instead of the date of the file. Archives restored from a backup end up in the right dated folders.
- Faster EXIF panel for Merrill and Quattro. Capture date, focal length and color mode are read from the start of the file, without loading the whole preview.
- Empty view. When the filters hide every photo, the screen says so instead of showing a photo that is not in the strip.
- Stack window. The save button is now simply Save…: the format is already chosen in the panel.

### Fixed
- Focal length on dp2 Quattro and dp3 Quattro. The EXIF panel showed 4 mm and 24 mm instead of 30 mm and 50 mm. Some sd Quattro lenses were affected too.
- Capture time of SD9–SD15 and first-generation DP cameras. It was shown one hour ahead (two in summer), also in exported files.
- Capture date in exports from Merrill and Quattro. TIFF, JPEG and DNG files now include the date the photo was taken.
- RAW filter. With only non-RAW photos in the folder, the photo stayed on screen after its thumbnail was hidden.
- All button. It left the color label filter active although the label buttons looked off.
- Histogram in the Develop panel. The blue and luminance curves were drawn narrower than red and green.

### Changed
- "As shot" color mode for Merrill and Quattro. Photos taken in Vivid, Portrait or other modes are now developed in that mode. Before, they were always developed in Standard.

## Release 2.6.0

### New
- **Import Photos from memory cards**: subfolders by date, optional renaming, a verified copy plus a backup to a second drive, and photos already imported are skipped.
- **IPTC templates** (author, copyright, keywords, location), applied while importing or later to any selection.
- **Color labels** (keys 6–9, as in Lightroom) and a label filter.
- Stars, rejects and labels shared with Lightroom, Bridge and Photo Mechanic through XMP: .xmp sidecars for RAW files, and optionally inside DNG and TIFF. Existing sidecars are updated, never replaced.
- Exported TIFF, JPEG and DNG files keep the stars, label and IPTC. An X3F exported as DNG reaches Lightroom with its rating.
- **Grid view**, a zoom navigator, and external editors (Ctrl+E). Merrill and Quattro X3F files are handed to Photoshop as a 16-bit TIFF.

### Fixed
- Merrill and SD14 at high ISO: cleaner shadows and no more magenta or green blotches.
- There is also a new User Manual (PDF) that describes every window and setting.

Free update for all license holders. The trial is 21 days with every feature.

## Release 2.5.2

### New Batch window
- Batch is now its own window (View › Batch Window), replacing the batch options in the Export panel.
- Add photos with B, with Add marked (Ctrl/Shift+click on thumbnails) or with Add all from strip. Remove them with Del.
- The list shows file, folder, rating and settings, and marks the photos that have their own adjustments (picked white balance, exposure, straighten).
- **Click a photo** to show it in the main window; double-click to open it in the Develop panel.
- Show in strip shows all batch photos in the thumbnail strip, from any folder.
- Choose Each photo's own settings or Same settings for all photos (a preset or the current Develop settings).
- Output: destination folder, Keep folder structure, Skip rejected photos.
- Batches can be saved as lists and loaded again later.
- Convert runs directly from the window, with progress and Stop.

### Highlight / Shadow warning (J)
- When browsing, the zebra shows highlights blown in the RAW data.
- In Develop/Export it updates live with the current settings: **highlights clipped** by the adjustments, and blue stripes over **clipped shadows**.

### Full resolution in Export
- The Export preview is now computed at **full resolution**: Noise Reduction, Clarity and Texture look exactly as in the exported file. Previously their effect was barely visible at reduced size.

### Viewing
**Clean View** (Tab): full screen with the photo only; rating and navigation keys keep working.
- Improved Full Screen (F11).
- Z toggles between Zoom 100% and Fit, with Fit and 1:1 buttons in the toolbar.
- Keyboard shortcuts are now shown in the menus.

### Thumbnail strip
New RAW only filter next to the rating filters.

## Release 2.5.1

Bug-fix release. Recommended for everyone using 2.5.0.

### Fixed
- **Per-photo adjustments when moving from the Batch panel.** Clicking a file name in the Batch list with the Export panel open showed the new photo but kept the previous photo's Exposure, Highlights, Fill Light and Straighten values. A change made after that could be saved on the previous photo instead of the one on screen. Each photo now shows its own settings, as it already did when using the arrow keys or the thumbnail strip.

### Changed
- The Export panel no longer has the "Strip / Batch" choice for Export All. To export the batch, click **Export…** in the Batch panel: the strip shows the batch photos and *Export All* exports them.
- The free trial now lasts 21 days.

## Release 2.5.0

### New
- **Batch** – collect the photos you want to export, from any folder, and export them all at once.
  - Press **B** (or the **B** button in the toolbar) to add the photo on screen to the batch, or remove it. With marked thumbnails (Ctrl/Shift+click), B adds all of them. Photos in the batch have a purple dot.
  - Click *N in batch* in the info bar to open the **Batch panel**. Click a file name or use the arrow keys to go to that photo, even in another folder: the strip shows the batch photos, so you can review and adjust them one after another with the Export panel open.
  - **Export…** opens the Export panel with the batch as the source of *Export All*, with your settings or a preset.
  - The batch is remembered after closing the app, follows moved or renamed photos, and can be saved as a list.
- **Straighten** – new slider in the Export panel (−15° to +15°) with automatic crop, plus a **Level** tool: drag along the horizon and the photo is leveled. Applied to TIFF and JPEG, also in *Export All*.

### Improved
- Exposure, Highlights and Fill Light are now remembered for each photo. *Export All* uses each photo's own adjustments.
- The EXIF panel shows *Adjusted* for photos with their own settings.

### Fixed
- The exposure of the previous photo was kept when moving to another photo with the Export panel open.
- Stacking fix.

Free update for all license holders.
**Download:** https://fastphotosorter.com/download

## Release 2.4.0

## What's new

### White balance eyedropper
- In the **Export panel** and in the **stacking window**, click the eyedropper button next to the white balance list (or press **W**), then click something that should be neutral grey or white. **Esc** cancels.
- If the spot is blown out, too dark or not neutral, a message tells you and you can simply click again.
- The picked white balance (**Custom (picked)**) belongs to the photo: it is remembered when you come back to it, also after restarting, and the EXIF panel shows **Picked**.
- **Export All** uses each photo's own picked white balance.
- **Export presets** can store a picked white balance. It is saved as the camera's white point, so it gives the same neutral on other photos from the same camera model, whatever their shot white balance. On photos from another camera model it is not applied, and a message says so.

### Better X3F decoding

**sd Quattro H**
- Colors matched to Sigma Photo Pro Standard, calibrated on ColorChecker series and real scenes: richer oranges and yellows, more natural reds, the same hue from shadows to highlights.
- Cleaner shadows: deep shadows a little brighter as in SPP, no green-yellow cast in near-black areas, no more small dark specks or purple-green blotches in dark areas.
- Small colored details, such as lettering on signs, keep their color.

**dp Quattro (dp0, dp1, dp2, dp3)**
- Now developed with the Quattro processing (until now they were treated like DP Merrill files): noise reduction, sharpening and edge handling made for the Quattro sensor, with sharpening tuned for the dp Quattro.
- Colors matched to Sigma Photo Pro on a ColorChecker: skies no longer purple-blue and over-saturated, richer foliage, dry grass and greens.
- Even color across the frame: no more pink or magenta drift near the edges and corners (most visible on the dp1 Quattro).

**All Quattro cameras**
- No more light halos along high-contrast edges (a horizon or a tree against the sky), and fewer white specks next to dark edges such as poles and window frames.

**All cameras**
- Texture strengthens real detail but no longer the sensor noise, so skies and flat areas stay smoother.
- With GPU acceleration, sharpening on DP Merrill, older Sigma cameras and Bayer RAW files is now exactly the same as on the CPU (it was slightly softer on the GPU).

## Fixed
- Export All swapped the Texture and Contrast values.

Thanks to dpreviewblog for the test files and the detailed feedback.

Updates are free for all 1.x and 2.x license holders.

## Release v2.3.0

### New
- **DNG export for Sigma X3F files.** Save a linear DNG and finish it in Lightroom, Camera Raw or another raw editor. White balance, tone and color are done there, starting from the shot's white balance. The DNG includes a preview for Windows Explorer. Works with Export All too.
- **Texture slider.** Brings out the grain of rock, bark and foliage without adding noise to skies. At 5 it matches Sigma Photo Pro; higher values go further. In the Export panel, the stacking window and presets.

### Improved
- sd Quattro H with DC lenses (e.g. 17-50mm F2.8 OS): files shot in APS-C crop mode now open and export correctly. Autofocus pixels are corrected across the whole frame.
- DNG files: brightness now matches Lightroom (BaselineExposure applied).
- Bayer RAW: LibRaw 0.22.3, faster Fujifilm X-Trans files, faster loading.
- Camera profiles: Adobe profiles for cameras such as the Fujifilm GFX 100 II are now found.
- LZW-compressed TIFF files are about 30% smaller.
- Adde RAF file support

### Fixed
- Bayer RAW: the Export panel opened with Auto white balance instead of the shot's white balance.

Free update for all license holders.

## Release v2.2.0

### Improved:
- **DP Merrill**: more accurate color across the whole frame. Fast Photo Sorter now applies the same lens color-shading correction as Sigma Photo Pro. Before, the corners lost red and the center had a slight magenta tint; colors are now even from edge to edge and match SPP.
- **DP Merrill**: brightness and shadows matched to Sigma Photo Pro. Shadows and mid-tones are a little brighter, as in SPP, and gray areas in the shadows no longer have a slight green cast. Highlights still keep more detail than in SPP.
- **Finer texture**. Sharpening no longer mistakes the fine texture of stone, bark and foliage for noise, so it keeps the same crisp, gritty detail you see in Sigma Photo Pro. This applies to all cameras.
- **Folder tree updates by itself.** Subfolders created, deleted or renamed outside Fast Photo Sorter appear and disappear on their own, and the photo count next to each folder stays up to date.
- **Camera profiles (DCP):**
- The EXIF panel shows the profile in use for Bayer RAW files. Hover over it to see which file it comes from, so you can tell an Adobe profile from one of your own.
- Adding, replacing or deleting a profile in its folder is picked up right away, without restarting. Fast Photo Sorter checks the folders when you open the Export panel and when you come back to the app.
- Preferences → Camera Profiles: the Fast Photo Sorter profiles folder is always the first in the list, and Open opens the selected folder in Explorer.
- A link to the Adobe Camera Raw installer, for those who have no Adobe software: it installs the profiles for most cameras. Then click Find Adobe Profiles.
### Bug Fix:
- A camera profile deleted from its folder stayed in use until Fast Photo Sorter was restarted.

## Release v2.1.0

### New:
- **Color modes**: the Sigma Photo Pro modes (Standard, Vivid, Neutral, Portrait, Landscape, FOV Classic Blue, Monochrome) plus three FPS looks: Classic Color, Classic BW and Classic BW Soft.
- **Highlights and Fill Light sliders** in the Export panel.
- **Camera profiles** for DNG, CR2, CR3, NEF, ARW, NEF and PEF files: FPS uses DCP profiles, found automatically if Adobe software is installed, for much better colour from non-Sigma cameras.

### Bug Fix:
- Stacking: fixed the yellow cast and blown highlights around bright light sources.
- SD Quattro H: fixed the pink cast with old firmware.
  
### Improved:
- Faster batch export.
- SD/DP Quattro: thin red and brown details keep their real color without losing sharpness.

## Release v2.0.0

### New
- **Stacking**: select two or more photos (or open an X3I file) and choose File → Stack / HDR Merge.
  - **HDR / Denoise**: merge bracketed exposures, or average shots at the same exposure to reduce noise (up to 16 frames).
  - **Long exposure (ND filter effect)**: average the frames by exposure time for smooth water and clouds (up to 64 frames, memory use stays constant).
  - Automatic alignment for hand-held shots, with local refinement.
  - **Remove ghosts** keeps moving subjects sharp, GPU-accelerated when available.
  - Works with Sigma X3F/X3I and with Bayer RAW (DNG, CR2, CR3, NEF, PEF, ARW).
- **Sigma X3I files** (dp/sd Quattro SFD mode) open in the thumbnail strip.
- **JPEG export** from the Export panel, Export All and the stacking window: adjustable quality, no chroma subsampling, color profile and EXIF embedded.

### Improved
- sd/dp Quattro: thin red and brown details keep their real color without losing sharpness.

### Licensing
- 2.0 is a free upgrade: every existing license covers all 1.x and 2.x versions.
- During the 14-day trial, exported files carry a watermark. It disappears when you activate a license.

Full changelog: https://fastphotosorter.com/changelog

## Release v1.4.0

### New:
- **Native RAW development and 16-bit TIFF export** for DNG, CR2, CR3, NEF and ARW
- **NEF and CR3** files are now supported
- **Faster full-size view for Bayer RAW files** (uses the embedded camera JPEG when native decoding is off)

### Bug Fix:
- the **Saturation slider** was ignored in single-image export

## Release v1.3.1

### Improved
- **Zebra in Compare**: the highlight clipping warning (J) is now shown on both images, A and B, at the same time.
- **View → Highlight Warning (J)**: new menu item to switch the zebra on and off.
- **Preferences**: while the Export panel is open, the Decoding Options are disabled, since they don't apply to the export preview.

Thanks to Serge for the suggestions.

## Release v1.3.0 

### New
- **GPU acceleration (OpenCL)** for noise reduction, sharpening and sd/dp Quattro RAW development.
  Enable or disable it with *Preferences → Use GPU*; the detected graphics card and its status are shown there.
  If the GPU is not available or fails, FPS falls back to the CPU automatically.
- **Highlight clipping warning (zebra)**: press **J** (or tick *Zebra (J)*) to show diagonal stripes over blown highlights.
  For X3F files it is computed from the RAW sensor data, so it shows real sensor saturation;
  for JPEG, TIFF, DNG and other RAW formats it is based on the displayed image.

### Improved
- **Blown highlights** on DP Merrill, sd/dp Quattro and early DP1/DP2 files now render as clean, neutral white
  instead of pink, magenta or grey casts.
- **Faster shadow noise reduction.**
- The photo on screen is always processed first: background preloading no longer delays it.
- Smoother response of the sliders while adjusting the export preview.

### Notes
- The zebra is shown on the main view only (not yet on the B side of Compare).
- Keyboard shortcuts (H) and the welcome screen now include the J key.

## Release v1.2.1  

Improved

More reliable license and update checks on unstable connections.
Added Compare images to context menu.

## Release v1.2.0

New

Saturation slider in the Export panel. Range 0–10, default 5 (unchanged). Lowering it brings oversaturated and clipped colors back into range before they are cut off, which recovers texture in strong reds, flowers and lights. At 0 the image becomes monochrome at the same brightness.
Export presets now store Saturation. Presets saved with earlier versions load with the default value (5).

Improved

SD14 / SD15: cleaner TIFF exports. The small dark speckles in shadows and mid-tones are gone, and noise reduction now works as expected across the whole slider range.
Merrill (DP1M / DP2M / DP3M, SD1 Merrill): finer detail. Sharpening and micro-contrast are now much closer to Sigma Photo Pro, without halos on edges.
sd Quattro H: more accurate colors and tones. Reds are rendered more faithfully, and shadows and overall brightness are better aligned with Sigma Photo Pro (checked on a ColorChecker).

---

## 🚀 How to Submit Feedback

To keep issues organized and easy to track, please use the **[Issues](../../issues)** tab.

### 🐛 Reporting a Bug
If you encounter a crash, rendering issue, or unexpected behavior:

1. Check the **[Issues](../../issues)** list to make sure the problem hasn't already been reported.
2. Click **New Issue** (select *Bug Report*) and provide:
   - **FPS Version:** (e.g., `v0.4.1`)
   - **Environment:** Windows version (e.g., Windows 11 23H2) and display resolution/scaling.
   - **Camera / File Format:** (e.g., Sigma SDQH, Quattro DP0, `.X3F`, `.DNG`, `.JPG`).
   - **Steps to Reproduce:** Clear, step-by-step instructions.
   - **Expected vs. Actual Behavior:** What you expected to happen vs. what actually occurred.
   - *(Optional)* Screenshots, screen recordings, or log files.

> ⚠️ **Note on X3F / RAW Files:** If an issue only occurs with a specific file or camera model, mentioning the camera model and shooting settings helps immensely when isolating decoding bugs.

---

### 💡 Requesting a Feature
Have an idea to speed up culling or improve the UI?

1. Open a new **Issue** (select *Feature Request*).
2. Describe:
   - The bottleneck or problem in your workflow it helps solve.
   - How you envision the feature working (e.g., keyboard shortcuts, UI controls, rating/tagging workflow).

---

## 💬 Discussions & General Feedback

For informal feedback, performance impressions, or general ideas, feel free to use the **[Discussions](../../discussions)** tab.

---

## 🛠 Project Status

FPS is under active development. Community and beta tester feedback directly shapes the roadmap—focusing on raw decoding speed, smooth zoom/pan interaction, keyboard workflows, and culling performance.

*Thank you for helping make FPS faster and more reliable!*
