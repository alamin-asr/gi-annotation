# GI Endoscopy Annotation Study

A browser-based tool for annotating a curated set of gastrointestinal endoscopy images from the public Kvasir-VQA-x1 dataset. The study interface supports image-level findings, bounding boxes, image quality and confidence ratings, and a short clinical question-and-answer pair. It is an annotation aid, not a diagnostic tool.

## Run the app

The app is static HTML, CSS, and JavaScript; there is no build step or package installation.

1. Serve the repository root over HTTP. For example, with Python 3:

   ```bash
   python3 -m http.server 8000
   ```

2. Open <http://localhost:8000/> in a browser.
3. Enter your annotator details, choose your assigned image set, and select **Start annotation**. Use **Guidelines** in the app for the annotation instructions.

A set can be preselected by adding its key to the URL, for example `?set=A`. Only use the set assigned to you. The image sets and their case lists are defined in `annotation_study/cases.js`.

## Annotating images

For each image, mark either **No abnormality** or draw a box around the main finding (and additional boxes for other lesions). Choose the finding type and severity when applicable, rate image quality and confidence, and enter a question and short reference answer. Select **Save and next** to save the annotation and continue. You can review previous images and edit saved answers.

## Saving and exporting

By default, progress is saved in the current browser's local storage. To resume, use the same browser, image set, and annotator name. Download your annotations regularly using **Download my annotations**; the app exports a `.jsonl` file with one JSON record per annotated image. The records include annotator details, annotation fields, normalized boxes and pixel-coordinate bounding boxes, and save-time metadata. Keep the downloaded file and submit it to the study team as instructed.

The app does not send data to a server by default. To enable automatic submission, set `SUBMIT_URL` in `index.html` to a Google Apps Script web-app endpoint you control. When configured, each saved annotation is sent to that endpoint. The repository does not include or configure that endpoint. Review your institution's requirements and obtain approval before enabling external submission.

The app describes the included images as public dataset images without patient identifiers. Annotation records include the annotator's name and optional professional details; avoid entering patient-identifying information in free-text fields and handle exported files according to your study's data-protection requirements. Browser storage can be lost when site data is cleared, so keep a downloaded backup.

## Repository contents

- `index.html` — the annotation interface, validation, browser storage, export, and optional submission configuration.
- `annotation_study/cases.js` — generated case lists and image-set definitions; do not edit by hand.
- `annotation_study/images/` — image files used by the study.
- `annotation_study/case_mapping.csv` — case-to-source metadata and sampling fields.
- `annotation_study/near_duplicate_replacements.csv` — records of images replaced during near-duplicate review.
- `annotation_study/sampling_report.txt` — summary of the image sampling and duplicate-replacement process.
