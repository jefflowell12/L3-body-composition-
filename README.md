# L3 body composition reader

A browser tool that measures visceral fat (VAT), subcutaneous fat (SAT), the VAT:SAT ratio, and skeletal muscle on one axial abdominal CT screenshot at the third lumbar vertebra (L3). Original CT files (DICOM) and paid software are not needed.

Developed by Jeffrey Lowell, MD, PhD.

**Research use only.** Not a medical device. Not for clinical decisions.

## Use

Open `index.html` in a current browser. There is nothing to install, and the page works without an internet connection. An example scan is included.

The page guides the reader through seven steps: load the screenshot, remove identifying information, enter the display window, confirm the ruler, label the scan, confirm the tissue outlines, and save the results as CSV.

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

## Privacy

- Images are processed in the browser. They are not uploaded or stored, and the page is set to block all outside connections.
- Saved readings (numbers and study codes) stay in that browser until cleared.
- **Never add screenshots, CSV exports, or any patient information to this repository.**

## Version

App version 1.2 (12/30/2026): outline confidence, slice level check, and comparison of slice position between scans of one patient. Six new columns are saved with each reading.

App version 1.1 (12/30/2026): new interface, no outside connections, quality checks and app version saved with each reading.

The measuring method is unchanged since version 1.0, locked 12/29/2026. Forty test readings gave identical areas in versions 1.0 and 1.2.

## Credits

- Outlining network trained on [SAROS](https://doi.org/10.1038/s41597-024-03337-6) (outlines [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); CT images from The Cancer Imaging Archive, CC BY 3.0 or 4.0).
- Slice level network trained on the [TotalSegmentator dataset](https://doi.org/10.5281/zenodo.10047292), CC BY 4.0.
- Outside test of the outlines: [AATTCT-IDS](https://doi.org/10.1016/j.compbiomed.2024.108628). None of its images are included here.
- Example image adapted from scan liver_100 of the [Medical Segmentation Decathlon](http://medicaldecathlon.com/), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). One slice, resized, with a ruler and invented header text added. The adapted image carries the same license.
- Typeface: IBM Plex Sans, SIL Open Font License 1.1.
