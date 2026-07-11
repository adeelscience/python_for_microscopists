# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is the supporting code for the **DigitalSreeni** YouTube channel (author: Dr. Sreenivas Bhattiprolu) — a teaching collection covering Python for image processing, machine learning, and deep learning, with a heavy emphasis on microscopy and scientific imaging. It is **not an application or library**: there is no package to build, no test suite, no `requirements.txt`, and no shared entry point. Each file (or numbered folder) is a self-contained lesson that maps to one YouTube episode.

Because of this, treat each script/notebook as an independent unit. Changes should stay scoped to the single lesson being edited; there is almost never a cross-file dependency to update.

## Layout and naming conventions

- Top-level files are named `<number>-<topic>.py` or `<number>_<topic>.py` (e.g. `022-denoising.py`, `348-Image similarity using VGG16...`). The leading number is the episode/tutorial order and is the primary way to locate a lesson.
- Multi-file lessons live in a directory named the same way (e.g. `228_semantic_segmentation_of_aerial_imagery_using_unet/`), containing the training/inference scripts and sometimes a model or helper module.
- `.py` and `.ipynb` versions of the same lesson may both exist; the `.py` files are typically written to be run cell-by-cell in Spyder/an IDE, not as strict command-line programs.
- `images/` holds sample input images shared by many of the early image-processing scripts. `other_files/` holds miscellaneous assets.
- Most scripts reference **local dataset paths and image files that are not committed** (downloaded from Kaggle, YouTube video descriptions, etc.). A script failing on a missing file/path is expected — the data must be supplied locally; do not "fix" it by inventing paths.

## Running lessons

There is no global command. Run an individual lesson directly:

```bash
python "022-denoising.py"
```

or open the corresponding notebook in Jupyter. Many `.py` files assume an interactive session (plots via `matplotlib`, results inspected in a variable explorer) rather than headless execution.

## Dependencies

There is no dependency manifest — each lesson imports only what it needs, and the required stack varies widely by topic. Install packages ad hoc per lesson. The most common libraries across the repo are: `numpy`, `keras`/`tensorflow`, `scikit-learn`, `scikit-image`, `opencv` (`cv2`), `matplotlib`, `pandas`, `seaborn`, `scipy`, `PIL`/`Pillow`, `tifffile`, and `glob`/`os`. Deep-learning lessons additionally use frameworks such as Detectron2, YOLO (ultralytics), the Matterport Mask R-CNN (`mrcnn`), `patchify`, `segment-anything`, `faiss`, and others depending on the episode.

## Conventions to preserve when editing

- Keep the author/license header block that many scripts start with (`__author__ = "Sreenivas Bhattiprolu"`, license line) and the YouTube URL comment near the top — these tie the code to its video.
- The teaching style is heavily commented, explaining *why* each step is done. Match that density when adding or modifying code; explanatory comments are a feature here, not clutter.
- Prefer clarity and step-by-step readability over refactoring into abstractions — the code is meant to be followed line-by-line by learners.
