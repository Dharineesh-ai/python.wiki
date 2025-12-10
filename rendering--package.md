a package is a directory with an __init__.py file, which lets you group related modules.

Visual pipeline in practice

    Base layer: TIFF image (tiff_viewer.py).

    Overlay layer: Grid of circles/rectangles (grid_overlay.py).

    Data layer: Quantification results (quantifier.py → table widget + CSV).


`image_tool/
│── main.py                  # Entry point: launches the PyQt5 app
│── ui_main.py               # PyQt5 UI (Qt Designer generated or hand-written)
│── viewer/                  # Visualization layer
│   ├── __init__.py
│   ├── tiff_viewer.py       # Base image rendering: zoom, pan, brightness, contrast
│   ├── grid_overlay.py      # Overlay layer: grids, circles, rectangles, move/rotate
│   ├── quantifier.py        # Data layer: measure pixel values under overlays
│   └── renderer.py          # Orchestrates TIFF + overlays + quantification together
│── utils/                   # Reusable helper functions
│   ├── image_ops.py         # Brightness/contrast adjustment functions
│   ├── transforms.py        # Rotation, translation, scaling math
│   ├── csv_export.py        # Save quantification results to CSV
│   └── file_io.py           # TIFF loading/saving utilities (multi-page support)
│── models/                  # Data models (optional, for clean separation)
│   ├── grid_shapes.py       # Classes for Circle, Rectangle, Grid
│   └── metrics.py           # Data structures for quantification results
│── assets/                  # Static resources
│   └── sample.tif           # Optional sample TIFF for testing
│── tests/                   # Unit tests (recommended)
│   ├── test_image_ops.py
│   ├── test_transforms.py
│   └── test_quantifier.py
│── requirements.txt         # Dependencies (PyQt5, matplotlib, numpy, pillow)
│── README.md                # Project overview & usage instructions
`
`image_tool/`
`│── main.py                  # Entry point: launches the PyQt5 app`
`│── ui_main.py               # PyQt5 UI (Qt Designer generated or hand-written)`
`│── viewer/                  # Visualization layer`
`│   ├── __init__.py`
`│   ├── tiff_viewer.py       # Base image rendering: zoom, pan, brightness, contrast`
`│   ├── grid_overlay.py      # Overlay layer: grids, circles, rectangles, move/rotate`
`│   ├── quantifier.py        # Data layer: measure pixel values under overlays`
`│   └── renderer.py          # Orchestrates TIFF + overlays + quantification together`
`│── utils/                   # Reusable helper functions`
`│   ├── image_ops.py         # Brightness/contrast adjustment functions`
`│   ├── transforms.py        # Rotation, translation, scaling math`
`│   ├── csv_export.py        # Save quantification results to CSV`
`│   └── file_io.py           # TIFF loading/saving utilities (multi-page support)`
`│── models/                  # Data models (optional, for clean separation)`
`│   ├── grid_shapes.py       # Classes for Circle, Rectangle, Grid`
`│   └── metrics.py           # Data structures for quantification results`
`│── assets/                  # Static resources`
`│   └── sample.tif           # Optional sample TIFF for testing`
`│── tests/                   # Unit tests (recommended)`
`│   ├── test_image_ops.py`
`│   ├── test_transforms.py`
`│   └── test_quantifier.py`
`│── requirements.txt         # Dependencies (PyQt5, matplotlib, numpy, pillow)`
`│── README.md                # Project overview & usage instructions`

image_tool/ │── main.py # Entry point: launches the PyQt5 app │── ui_main.py # PyQt5 UI (Qt Designer generated or hand-written) │ │── viewer/ # Visualization layer │ ├── init.py │ ├── tiff_viewer.py # Base image rendering: zoom, pan, brightness, contrast │ ├── grid_overlay.py # Overlay layer: grids, circles, rectangles, move/rotate │ ├── quantifier.py # Data layer: measure pixel values under overlays │ └── renderer.py # Orchestrates TIFF + overlays + quantification together │ │── utils/ # Reusable helper functions │ ├── image_ops.py # Brightness/contrast adjustment functions │ ├── transforms.py # Rotation, translation, scaling math │ ├── csv_export.py # Save quantification results to CSV │ └── file_io.py # TIFF loading/saving utilities (multi-page support) │ │── models/ # Data models (optional, for clean separation) │ ├── grid_shapes.py # Classes for Circle, Rectangle, Grid │ └── metrics.py # Data structures for quantification results │ │── assets/ # Static resources │ └── sample.tif # Optional sample TIFF for testing │ │── tests/ # Unit tests (recommended) │ ├── test_image_ops.py │ ├── test_transforms.py │ └── test_quantifier.py │ │── requirements.txt # Dependencies (PyQt5, matplotlib, numpy, pillow) │── README.md # Project overview & usage instructions
