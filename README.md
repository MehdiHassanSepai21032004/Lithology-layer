# Lake Sediment Lithology Plotter

A Python-based tool for generating high-resolution lithological column diagrams from lake sediment core data using **Matplotlib** and **Pandas**.

This project provides a simple and customisable approach to visualising sediment lithology across different depth intervals. It uses distinct colours, hatch patterns, and lithological labels to represent sediment characteristics in a clear, publication-quality stratigraphic figure.

## Features

- **Lithological visualisation:** Generates vertical lithological columns from sediment depth intervals.
- **Custom colour schemes:** Assigns individual colours to different sediment layers.
- **Hatch patterns:** Uses different patterns to visually distinguish lithological units.
- **Depth representation:** Displays sediment depth along an inverted vertical axis, with the surface at the top.
- **Lithological labels:** Adds sediment descriptions within each corresponding interval.
- **High-resolution export:** Saves figures at 1200 DPI for scientific publications and presentations.
- **Customisable layout:** Allows users to modify colours, hatch patterns, figure dimensions, labels, and output filenames.

## Example Lithological Units

The current example uses a 100 cm lake sediment core divided into ten intervals.

| Depth Interval (cm) | Lithology |
|---|---|
| 0–10 | Peaty Clay |
| 10–20 | Clayey Peat |
| 20–30 | Silty Clay |
| 30–40 | Clay |
| 40–50 | Clay |
| 50–60 | Sandy Clay |
| 60–70 | Silty Sand |
| 70–80 | Fine Sand |
| 80–90 | Sand |
| 90–100 | Sand |

## Requirements

The project uses the following Python libraries:

- Python 3
- Matplotlib
- Pandas

Install the required libraries using:

```bash
pip install matplotlib pandas
```

## Installation

Clone this repository:

```bash
git clone https://github.com/your-username/your-repository-name.git
```

Navigate to the project directory:

```bash
cd your-repository-name
```

## Usage

1. Open the Python script.
2. Define the sediment depth intervals and corresponding lithological descriptions.
3. Customise the colours and hatch patterns.
4. Execute the script to generate the lithological column.

Run the script using:

```bash
python lithology.py
```

**Note:** Replace `lithology.py` with the actual name of your Python script.

## Customisation

### 1. Modify sediment data

Edit the `data` variable to incorporate your own sediment core observations.

```python
data = [
    (0, 10, "Peaty Clay"),
    (10, 20, "Clayey Peat"),
    (20, 30, "Silty Clay"),
]
```

Each tuple contains:

`(Top depth, Bottom depth, Lithological description)`

### 2. Modify colours

Use hexadecimal colour codes or standard Matplotlib colour names.

```python
colors = [
    "#111111",
    "#2b1800",
    "#5a5a5a",
    "#808080"
]
```

### 3. Modify hatch patterns

Different hatch patterns can be assigned to sediment intervals to improve lithological differentiation.

```python
hatches = [
    "....",
    "..--",
    "-",
    "----",
    "-/",
    "-.",
    "oO",
    "o",
    "O",
    "O."
]
```

### 4. Export the figure

The figure is saved as a high-resolution PNG image.

```python
save_lithology("Lake.png", dpi=1200)
```

The output filename and resolution can be changed according to publication requirements.

## Output

The script generates:

**`Lake.png`**

The resulting figure represents the vertical distribution of lithological units throughout the sediment core, with depth intervals, lithological labels, colours, and hatch patterns.

## Applications

This script can be useful for:

- Lake sediment core lithological documentation.
- Quaternary palaeoenvironmental investigations.
- Sedimentological and stratigraphic studies.
- Palaeolimnological research.
- Preparation of lithological figures for scientific manuscripts, reports, and presentations.

## Future Improvements

Potential extensions include:

- Integration of sediment grain-size data.
- Automated lithological classification.
- Multiple sediment core visualisation.
- Integration with pollen and geochemical stratigraphic diagrams.
- Export in PDF, SVG, and TIFF formats.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data processing and plotting |
| Matplotlib | Lithological column visualisation |
| Pandas | Sediment interval data management |

## Author

**[Your Name]**

Research interests: Geology, Sedimentology, Palaeoenvironmental Reconstruction, Palaeolimnology, and Geospatial Data Analysis.

## License

This project is intended for academic, educational, and research purposes. Add an appropriate open-source license, such as the MIT License, to the repository if you wish to permit reuse and modification.

---

**Keywords:** Python, Matplotlib, Pandas, Lithology, Lake Sediment, Sediment Core, Stratigraphy, Palaeoenvironment, Palaeolimnology, Scientific Visualization.
