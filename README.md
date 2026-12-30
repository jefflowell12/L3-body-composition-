# L3 body composition reader

A step-by-step web page that measures visceral fat (VAT), subcutaneous fat (SAT), the VAT:SAT ratio, and skeletal muscle on one axial abdominal CT screenshot at L3. Mesenteric fat can be added with an optional hand-drawn loop.

It is a single file, `index.html`. There is nothing to install.

## Privacy

- Pictures are read inside the browser. They are not uploaded or saved, and the page is set to block outgoing data.
- Saved readings (numbers and study IDs) stay in that browser until they are cleared.
- **Never add screenshots, CSV exports, or any patient information to this repository.** It is public, and GitHub keeps old versions.

## Status

Unvalidated research prototype. Not for clinical decisions. In 20 public CT patients it had never seen, fat areas read from simulated screenshots differed from human-reviewed measurements by 2 to 3% on average. Accuracy on real Epic screenshots and agreement between readers have not been measured yet. The details are on the page under "How it works, and how accurate it is."

## Updating

Replace `index.html` with the newer file of the same name and commit.

## Credit

The example image is adapted from scan liver_100 of the [Medical Segmentation Decathlon](http://medicaldecathlon.com/), used under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). One slice was taken, resized, and given a ruler line and invented header text. The adapted image carries the same license.

The outlining model was trained on CT scans and human-corrected outlines from [SAROS](https://doi.org/10.1038/s41597-024-03337-6) (outlines [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), source scans from The Cancer Imaging Archive under CC BY 3.0 or 4.0). No local patient data was used.
