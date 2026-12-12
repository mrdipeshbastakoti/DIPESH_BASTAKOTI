# Image to Text: Printed English OCR

A beginner-friendly Digital Image Processing project that reads **printed English text** from an image. It shows each image-processing stage, sends the original and processed images to Tesseract OCR, and compares the recognition results.

The project demonstrates how grayscale conversion and adaptive thresholding can help OCR when a page has uneven lighting. It is an experiment for learning: results depend on image quality, font, size, and layout.

## What happens to an image?

1. Open a color image with OpenCV.
2. Convert its BGR pixels to grayscale (one brightness value per pixel).
3. Use adaptive thresholding to make a black-and-white image. It calculates a local threshold over a 41 × 41 neighborhood, with an adjustment of 12.
4. Save the original, grayscale, and binary images so the stages can be inspected.
5. Ask Tesseract to recognize the printed English text using page segmentation mode 6 (a single uniform block of text).
6. Optionally compare the OCR output with a manually typed reference using word-level edit distance.

The main command-line pipeline is in `image_to_text.py`; `evaluate.py` runs the experiment on the three included images and writes `results.csv`. The notebook presents the same work as small checkpoints, then shows related image-processing examples.

## Project contents

| File or folder | Purpose |
|---|---|
| `Image_to_Text.ipynb` | Step-by-step notebook with checkpoints and explanations |
| `image_to_text.py` | Processes one image and saves OCR output and intermediate images |
| `evaluate.py` | Runs the three-example comparison and calculates word errors |
| `inputs/` | Clear, shadowed, and small versions of the same printed sample |
| `references/` | Correct text used as the comparison target for each sample |
| `outputs/` | Example intermediate images, OCR text, and histogram/noise demonstrations |
| `results.csv` | Recorded word-error comparison for the three sample conditions |
| `tessdata/eng.traineddata` | English language data used by Tesseract |
| `requirements.txt` | Python packages used by the notebook and scripts |

## Set up once on Windows

Use **Miniconda Prompt** or the VS Code terminal opened as Command Prompt/PowerShell. First, move into the project folder:

```bat
cd /d "C:\path\to\Image_to_Text"
```

Create and activate a Python environment (you only create it once):

```bat
conda create -n dip python=3.12
conda activate dip
python -m pip install -r requirements.txt
```

Install the **Tesseract OCR program** once. If Conda package downloads work on your network, run:

```bat
conda install -c conda-forge tesseract
```

The language data `eng.traineddata` is already in this project's `tessdata` folder. The Python environment and Tesseract program are separate: Python runs the project; Tesseract performs the text recognition.

In VS Code, open this project folder, choose the `dip` Python interpreter (or notebook kernel), and open the integrated terminal. Activate the environment there with `conda activate dip` if it is not already active.

## Run the project

To reproduce the included comparison:

```bat
python evaluate.py
```

To process one image:

```bat
python image_to_text.py "inputs\shadow.png"
```

The script creates a folder such as `outputs/shadow/`. It saves `original.png`, `grayscale.png`, and `binary.png`, plus `original.txt` and `binary.txt`. Open `binary.txt` to see the extracted text.

To try your own photo, copy a **clear, upright image of printed English** into `inputs` (for example, `my_photo.jpg`) and run:

```bat
python image_to_text.py "inputs\my_photo.jpg"
```

The file path can be JPG or PNG. The script creates `outputs/my_photo/`. If you want to include your image in the scored comparison, also make a UTF-8 text file named `references/my_photo.txt` containing the correct text, then run `python evaluate.py`. The evaluation script is set up for PNG files in `inputs/`.

For the notebook, open `Image_to_Text.ipynb`, select the same `dip` kernel, and run cells from top to bottom. Checkpoint 2 chooses the image path.

## Example experiment

The error count is the minimum number of word insertions, deletions, or substitutions needed to change the OCR output into the correct reference text. Lower is better.

| Image condition | Words in reference | Errors before thresholding | Errors after thresholding |
|---|---:|---:|---:|
| Clear | 22 | 0 | 0 |
| Shadow | 22 | 20 | 0 |
| Small | 22 | 20 | 19 |

This example shows that thresholding helped the shadowed sample, while it did not recover the tiny text. It is one small experiment, not a guarantee that preprocessing improves every image.

## Limits

- This version is configured for **printed English** (`-l eng`). It is not a handwriting reader, and it does not translate text.
- A blurry, tilted, very small, decorative, or heavily textured image may produce errors. Crop the page and take a sharp, straight photo with good light.
- For large paragraphs, multiple columns, Korean, or handwriting, the OCR language/model and page-layout settings would need to change.
- `results.csv` is reproducible only when Tesseract and its settings behave compatibly with the recorded run.

## Troubleshooting

- **`ModuleNotFoundError: cv2` or `matplotlib`:** In the selected `dip` environment, run `python -m pip install -r requirements.txt`, then restart the notebook kernel.
- **Tesseract not found:** Install Tesseract and restart the terminal/VS Code so its executable can be found. The project includes English language data, but not the Tesseract executable.
- **`FileNotFoundError` for a reference:** Add a matching text file under `references/`, or run the single-image command instead of `evaluate.py`.
- **Wrong notebook kernel:** Use the kernel selector at the top right of the notebook and select the same environment where the packages were installed.

## License note

The sample text/images and code are provided for this class demonstration. The English Tesseract model is distributed separately under the license notice in `tessdata/COPYRIGHT.txt`.
