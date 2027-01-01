# L3 body composition reader

A browser tool that measures visceral fat (VAT), subcutaneous fat (SAT), the VAT:SAT ratio, and skeletal muscle on one axial abdominal CT screenshot at the third lumbar vertebra (L3). Original CT files (DICOM) and paid software are not needed.

Developed by Jeffrey Lowell, MD, PhD.

**Research use only.** Not a medical device. Not for clinical decisions.

## Use

Open `index.html` in a current browser. There is nothing to install, and the page works without an internet connection. An example scan is included.

The page guides the reader through seven steps: load the screenshot, remove identifying information, confirm the display window, confirm the ruler, label the scan, confirm the tissue outlines, and save the results as CSV. The cleaned image can be saved too, as a PNG.

## Accuracy

The measuring method was locked and then tested on 20 public CT patients it had not seen, using simulated viewer screenshots compared with human-reviewed outlines on the original CT data.

| Measure | Mean error | Largest error | ICC |
|---|---|---|---|
| Visceral fat | 2.2% | 14.5% | 0.9998 |
| Subcutaneous fat | 2.7% | 11.2% | 0.9992 |
| VAT:SAT ratio | 2.9% | 7.3% | 0.9973 |
| Skeletal muscle | 1.1% | 3.6% | 0.9983 |

Agreement between readers and accuracy on screenshots from hospital viewers have not yet been measured. The page has more detail under "Methods and accuracy."

The outlines were also compared with fat drawn entirely by hand in 300 patients from another hospital (3,213 slices). Typical overlap was 98% for visceral and for subcutaneous fat.

## Automatic checks

The page raises warnings but never changes an outline or a measurement on its own.

- **Outline confidence** (high, moderate, or low), with the least certain areas shaded. In the 300 outside patients, no slice rated high fell below 90% overlap with the hand-drawn outline.
- **Slice level**, estimated from the one image. Mean error was 7.4 mm in 57 patients from other hospitals. The reader must still confirm L3 on the sagittal view.
- **Slice position between scans** of the same study ID.

## Text read from the screenshot

Before any text is erased, the page reads the number beside the ruler and looks for the display window, CT date, series, image number, slice thickness, and IV contrast. It shows each piece of text it used, and the reader confirms or corrects the entry. All other text, such as names, record numbers, and birth dates, is dropped. The pieces themselves are never saved.

- **Ruler length.** Of 200 simulated screenshots with varied fonts, sizes, and colors, 190 were read correctly, 10 were left for the reader to type, and none were misread.
- **Window and scan details.** Of 3,367 details in 600 simulated screenshots with ten viewer layouts, 96.6% were filled in correctly, 3.3% were left for the reader to type, and 0.1% were wrong. No piece contained part of a name, record number, or birth date. Real viewers vary more, so some details will be missed.

## Saved images

- **Two copies.** A plain PNG and one with the tissue colors. Both have the results and scan details printed in the top left corner, on black space beside the patient.
- **Reading a scan again.** Open the plain PNG on the first step. The page removes the label and fills in the window, ruler, and scan details. In testing, 80 saved images from 20 patients gave back identical pixels and areas.
- **Keep the file as saved.** Resizing it, converting it to JPEG, or pasting it into another program changes the pixels. Such a copy can still be read, but areas then differed by about 1% on average and by up to 15%.
- **The copy with colors** is for review and figures. It cannot be read again.

## Privacy

- Images are processed in the browser. They are not uploaded, and the page is set to block all outside connections.
- An image is kept only if the reader saves it, and only the cleaned version can be saved.
- A full scan date is an identifier under the [HIPAA Safe Harbor rule](https://www.hhs.gov/hipaa/for-professionals/special-topics/de-identification/index.html). Saved images show the scan date and the study ID, in print and as text inside the file, so keep them with the study's other protected files.
- Readings (numbers and the details typed on the Label step) stay in that browser until cleared. The CSV holds the full scan date.
- **Never add screenshots, saved scans, CSV exports, or any patient information to this repository.**

## Version

App version 1.4 (1/1/2027): shorter Label step, limited to what the viewer shows (study ID, reader initials, scan date, series and image number, IV contrast, slice thickness). The ruler length, display window, and scan details are read from the screenshot where possible and confirmed by the reader. The CSV drops the fields that are no longer asked for. Readings saved by earlier versions keep them.

App version 1.3 (1/1/2027): saves the cleaned image as a labeled PNG and opens it again. The Label step adds scan date, sex, age, weight (with BMI), series and image number, contrast phase, and slice thickness. Ten new columns are saved with each reading.

App version 1.2 (12/30/2026): outline confidence, slice level check, and comparison of slice position between scans of one patient. Six new columns are saved with each reading.

App version 1.1 (12/30/2026): new interface, no outside connections, quality checks and app version saved with each reading.

The measuring method is unchanged since version 1.0, locked 12/29/2026. Forty test readings gave identical areas in versions 1.0 and 1.4.

## Credits

- Outlining network trained on [SAROS](https://doi.org/10.1038/s41597-024-03337-6) (outlines [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); CT images from The Cancer Imaging Archive, CC BY 3.0 or 4.0).
- Slice level network trained on the [TotalSegmentator dataset](https://doi.org/10.5281/zenodo.10047292), CC BY 4.0.
- Outside test of the outlines: [AATTCT-IDS](https://doi.org/10.1016/j.compbiomed.2024.108628). None of its images are included here.
- Example image adapted from scan liver_100 of the [Medical Segmentation Decathlon](http://medicaldecathlon.com/), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). One slice, resized, with a ruler and invented header text added. The adapted image carries the same license.
- Typeface: IBM Plex Sans, SIL Open Font License 1.1.
