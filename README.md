# Image-to-ASCII Converter

A Python command-line utility that turns raster images into text-based ASCII art by mapping average tile luminance to grayscale character ramps.

## How It Works

1. Opens the input image and converts it to 8-bit grayscale (`L` mode) using Pillow.
2. Calculates tile dimensions based on target columns (`--cols`) and vertical aspect scaling (`--scale`, default `0.43`).
3. Computes the average brightness of each tile with NumPy and maps it to either a 70-character (`--morelevels`) or 10-character ramp.
4. Writes the resulting ASCII grid line by line to a text file (default `out.txt`).

## Requirements

- Python 3
- `Pillow` (`PIL`)
- `numpy`

Install dependencies:

```bash
pip install pillow numpy
