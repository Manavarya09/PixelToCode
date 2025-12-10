# Screenshot-to-Code

A simple demo project that converts GUI DSL tokens generated from screenshots into runnable code (HTML/Android/iOS). The project contains a small compiler and mapping files to translate a compact GUI DSL into platform-specific scaffold code.

> This project is based on work by Tony Beltramelli (author attribution maintained). It contains examples and notebooks showing how to train and evaluate models that predict DSL tokens from screenshots.

---

## Table of contents

- [About](#about)
- [Structure](#structure)
- [Quick Start](#quick-start)
- [Usage: Compilers](#usage-compilers)
- [Notebooks / Training](#notebooks--training)
- [DSL & Mappings](#dsl--mappings)
- [Dependencies](#dependencies)
- [Contributing](#contributing)
- [License & Credits](#license--credits)

---

## About

This repository demonstrates an approach to automatically generate UI code from GUI DSL (Domain-Specific Language) tokens predicted by a neural network from screenshots. It includes:

- A set of platform-specific DSL mapping files to output HTML, Android XML, and iOS Storyboard files.
- A small compiler that parses a DSL (.gui) file and composes the final output using those mapping templates.
- Example evaluation datasets and Jupyter notebooks that demonstrate training/evaluating models that produce DSL tokens.

The DSL itself describes nested UI layout elements (rows, stacks, buttons, etc.) and maps these tokens to code in different platforms via JSON templates found in `Bootstrap/compiler/assets/`.

---

## Structure

Key folders:
- `Bootstrap/` – the core of the demo: compilers, example resources and notebooks (training, testing, and the DSL mapping files).
  - `Bootstrap/compiler/` – compiler scripts and classes
  - `Bootstrap/compiler/assets/` – DSL-to-platform mapping JSON
  - `Bootstrap/resources/` – sample vocab, evaluation dataset and example screenshot
- `Hello_world/` – a simple training notebook demonstrating minimal model example
- `HTML/` – HTML examples and demo files

---

## Quick Start

Prerequisites:
- Python 3.7+ recommended
- A Python virtual environment

Example environment setup (macOS / zsh):

```bash
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
# Optional: pip install -r requirements.txt  (see dependencies below)
```

Compile an example `.gui` file (HTML):

```bash
# From the repo root
python3 Bootstrap/compiler/web-compiler.py Bootstrap/resources/eval_light/00CDC9A8-3D73-4291-90EF-49178E408797.gui
# Output: Bootstrap/resources/eval_light/00CDC9A8-3D73-4291-90EF-49178E408797.html
```

Compile for Android / iOS (similar pattern):

```bash
python3 Bootstrap/compiler/android-compiler.py Bootstrap/resources/eval_light/00CDC9A8-3D73-4291-90EF-49178E408797.gui
python3 Bootstrap/compiler/ios-compiler.py Bootstrap/resources/eval_light/00CDC9A8-3D73-4291-90EF-49178E408797.gui
```

Tips:
- Each compiler script constructs the output filename in the same directory based on the input (.gui) file's name.
- Mappings are defined in JSON files in `Bootstrap/compiler/assets` and can be swapped/extended to adapt outputs.

---

## Usage: Compilers

The compilers provided are small wrappers around a common `Compiler` class which reads the DSL mapping JSON and composes the final string.

- `Bootstrap/compiler/classes/Compiler.py` – Contains the core parser and renderer.
- `Bootstrap/compiler/android-compiler.py` – Converts DSL to Android XML
- `Bootstrap/compiler/web-compiler.py` – Converts DSL to HTML (Bootstrap templates)
- `Bootstrap/compiler/ios-compiler.py` – Converts DSL to iOS storyboard XML

How it works (high level):
1. The `.gui` file contains a nested DSL describing the layout (e.g., `header { btn-inactive, btn-active }`).
2. The compiler converts tokens into a flat mapping by reading the JSON templates in `assets/*.json`.
3. The output file (HTML, XML, Storyboard) is written to the same directory as the `.gui`.

---

## Notebooks / Training

Jupyter notebooks are available to explore the dataset and model training workflows:
- `Bootstrap/Bootstrap.ipynb` – (project bootstrap & overview)
- `Bootstrap/test_model_accuracy.ipynb` – Example evaluation workflow using a trained model and BLEU-score evaluation
- `Hello_world/hello_world.ipynb` – Minimal Keras example (Hello World) showing how screenshots can map to HTML tokens.

Usage example (run the test/evaluation notebook):

```bash
# Start Jupyter
jupyter notebook
# Open Bootstrap/test_model_accuracy.ipynb and follow instructions in the cells
```

Notebooks refer to resources and pretrained model checkpoints that are not included here (weights, model.json, etc.). Use the included example data in `Bootstrap/resources` for testing the compile/deploy flow using `.npz` and `.gui` tokens.

---

## DSL & Mappings

- DSL sample (stored as a `.gui` file):

```txt
header {
  btn-inactive, btn-active, btn-inactive
}
row {
  single { small-title, text, btn-green }
}
```

- `assets/*.json` files map token keys (e.g., `btn-green`, `row`, `body`) to output platform code templates. The compiler fills placeholders with JS, CSS, or platform-specific IDs and text.

You can customize or add your own mapping file to generate different UI frameworks or styles.

---

## Dependencies

Notebooks and some scripts rely on deep learning libraries. A recommended minimal `requirements.txt` could include:

```
# core
numpy
pillow
h5py
# deep learning
keras
tensorflow
# notebooks
notebook
ipython
# utilities
nltk
tqdm
```

Install via:

```bash
pip install -r requirements.txt
```

Note: Project was originally demonstrated with Keras and an older TF backend; modern Keras + TF versions may require minor compatibility changes.

---

