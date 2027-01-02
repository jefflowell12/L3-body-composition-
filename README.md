# L3 body composition reader

A browser tool that measures visceral fat (VAT), subcutaneous fat (SAT), the VAT:SAT ratio, and skeletal muscle on one axial abdominal CT screenshot at the third lumbar vertebra (L3). Original CT files (DICOM) and paid software are not needed.

Developed by Jeffrey Lowell, MD, PhD.

**Research use only.** Not a medical device. Not for clinical decisions.

## Use

Open `index.html` in a current browser. There is nothing to install, and the page works without an internet connection. An example scan is included.

The page guides the reader through seven steps: load the screenshot, remove identifying information, confirm the display window, confirm the ruler, label the scan, confirm the tissue outlines, and save the results as CSV. The cleaned image can be saved too, as a PNG.

**Leave the viewer's own brightness and contrast.** Any soft tissue window works if it starts at -95 HU or lower and ends at 150 HU or higher, such as W 400 L 40, W 350 L 60, or W 300 L 40. A picture of the whole screen is fine.

**Editing.** Lines can be dragged in any direction or redrawn freehand. A round brush, adjustable in size, covers or brings back parts of the picture during cleaning.

## Accuracy

Measuring method 2.0 was locked and then tested on 25 public CT patients it had not seen, at seven display windows, using simulated viewer screenshots compared with human-reviewed outlines on the original CT data.

| Measure | Mean error (largest), W 400 L 40 | Mean error (largest), W 300 L 40 | Lowest ICC of seven windows (lower 95% limit) |
|---|---|---|---|
| Visceral fat | 2.2% (6.1%) | 2.1% (6.0%) | 0.998 (0.996) |
| Subcutaneous fat | 3.3% (12.2%) | 3.7% (14.7%) | 0.994 (0.881) |
| VAT:SAT ratio | 3.1% (12.6%) | 4.2% (16.8%) | 0.988 (0.971) |
| Skeletal muscle | 1.3% (6.4%) | 1.4% (6.3%) | 0.998 (0.984) |

Subcutaneous fat reads about 6 cm² low, mostly because the outer 1.8 mm at the skin is left out on purpose. Its lower ICC limit was therefore just short of the preset mark of 0.90 at four of the seven windows. All other preset marks were met.

Agreement between readers and accuracy on screenshots from hospital viewers have not yet been measured. The page has more detail under "Methods and accuracy."

The outlines were also compared with fat drawn entirely by hand in 300 patients from another hospital, one slice each. Median overlap was 98% for visceral fat and 97% for subcutaneous fat.

## Automatic checks

The page raises warnings but never changes an outline or a measurement on its own.

- **Outline confidence** (high, moderate, or low), with the least certain areas shaded. In the 300 outside patients, none of the 236 rated high fell below 90% overlap with the hand-drawn outline.
- **Slice level**, estimated from the one image. Mean error was 7.4 mm in 57 patients from other hospitals. The reader must still confirm L3 on the sagittal view.
- **Slice position between scans** of the same study ID.
- **Skin edge**, when no skin can be seen on more than 8% of the outline, because the scan may have cut the patient off. In testing this caught 9 of 24 such patients and gave a false warning in 5 of 45 others.
- **Swelling under the skin**, when more than a quarter of that layer is denser than fat. Subcutaneous fat then reads too low.

## Text read from the screenshot

Before any text is erased, the page reads the number beside the ruler and looks for the display window, CT date, series, image number, slice thickness, and IV contrast. It shows each piece of text it used, and the reader confirms or corrects the entry. All other text, such as names, record numbers, and birth dates, is dropped. The pieces themselves are never saved.

- **Ruler length.** Of 200 simulated screenshots with varied fonts, sizes, and colors, 190 were read correctly, 10 were left for the reader to type, and none were misread.
- **Window and scan details.** Of 3,367 details in 600 simulated screenshots with ten viewer layouts, 96.6% were filled in correctly, 3.3% were left for the reader to type, and 0.1% were wrong. No piece contained part of a name, record number, or birth date. Real viewers vary more, so some details will be missed.

## Saved images

- **Two copies.** A plain PNG and one with the tissue colors. Both have the results and scan details printed in the top left corner, on black space beside the patient.
- **Reading a scan again.** Open the plain PNG on the first step. The page removes the label and fills in the window, ruler, and scan details. In testing, 40 saved images from 10 patients gave back identical pixels and areas.
- **Keep the file as saved.** Resizing it, converting it to JPEG, or pasting it into another program changes the pixels. Such a copy can still be read, but areas then differed by about 2% on average and by up to 15%.
- **The copy with colors** is for review and figures. It cannot be read again.

## Privacy

- Images are processed in the browser. They are not uploaded, and the page is set to block all outside connections.
- An image is kept only if the reader saves it, and only the cleaned version can be saved.
- A full scan date is an identifier under the [HIPAA Safe Harbor rule](https://www.hhs.gov/hipaa/for-professionals/special-topics/de-identification/index.html). Saved images show the scan date and the study ID, in print and as text inside the file, so keep them with the study's other protected files.
- Readings (numbers and the details typed on the Label step) stay in that browser until cleared. The CSV holds the full scan date.
- **Never add screenshots, saved scans, CSV exports, or any patient information to this repository.**

## Version

**App version 2.0 (1/1/2027), measuring method 2.0.** The outlining network was retrained at many display windows, so narrow ones now work. In versions 1.0-1.4, windows narrower than W 400 could give wrong outlines. Skin is no longer counted as muscle. Lines move freely, the cleaning tool is a round brush, and pictures of the whole screen are cleaned correctly. When no window is shown, the page offers an estimate. The page also warns when a patient may be cut off or swollen. Two new columns, `skin_not_seen_pct` and `under_skin_dense_pct`, are saved with each reading. **Scans read with an earlier version should be read again**, so that all readings in a study use one method.

App version 1.4 (1/1/2027): shorter Label step, limited to what the viewer shows (study ID, reader initials, scan date, series and image number, IV contrast, slice thickness). The ruler length, display window, and scan details are read from the screenshot where possible and confirmed by the reader. The CSV drops the fields that are no longer asked for. Readings saved by earlier versions keep them.

App version 1.3 (1/1/2027): saves the cleaned image as a labeled PNG and opens it again. The Label step adds scan date, sex, age, weight (with BMI), series and image number, contrast phase, and slice thickness. Ten new columns are saved with each reading.

App version 1.2 (12/30/2026): outline confidence, slice level check, and comparison of slice position between scans of one patient. Six new columns are saved with each reading.

App version 1.1 (12/30/2026): new interface, no outside connections, quality checks and app version saved with each reading.

Versions 1.0 to 1.4 used measuring method 1.0, locked 12/29/2026.

## Credits

- Outlining network trained on [SAROS](https://doi.org/10.1038/s41597-024-03337-6) (outlines [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); CT images from The Cancer Imaging Archive, CC BY 3.0 or 4.0).
- Slice level network trained on the [TotalSegmentator dataset](https://doi.org/10.5281/zenodo.10047292), CC BY 4.0.
- Outside test of the outlines: [AATTCT-IDS](https://doi.org/10.1016/j.compbiomed.2024.108628). None of its images are included here.
- Example image adapted from scan liver_100 of the [Medical Segmentation Decathlon](http://medicaldecathlon.com/), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). One slice, resized, with a ruler and invented header text added. The adapted image carries the same license.
- Typeface: IBM Plex Sans, SIL Open Font License 1.1.
