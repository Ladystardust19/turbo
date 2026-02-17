# CLAUDE.md

## Project Overview

This repository contains Jupyter notebooks for the **MCT4052** course (Music and Machine Learning) at the University of Oslo, Department of Musicology. The notebooks form a workshop series on extracting audio and MIDI features for use in machine learning pipelines.

The repository also includes student work (`Untitled*.ipynb`) that applies the workshop techniques to a personal audio dataset of segmented WAV files.

## Repository Structure

```
turbo/
├── CLAUDE.md                          # This file
├── LICENSE                            # MIT License
├── Workshop1a - Features Extraction from Audio Files.ipynb
├── Workshop1b - Features Extraction from MIDI Files.ipynb
├── Workshop1c - Handling Features for ML.ipynb
├── Workshop2a - Computing and Organizing Features from Database.ipynb
├── Untitled.ipynb                     # Student experimentation notebook
├── Untitled1.ipynb                    # Student experimentation notebook
└── Untitled2.ipynb                    # Student experimentation notebook
```

### Workshop Notebooks (Instructor-Authored)

These are authored by Stefano Fasciani and follow a structured pedagogical sequence:

- **Workshop1a**: Loading audio files with librosa, plotting waveforms, computing scalar features (RMS energy, spectral centroid) via block processing (STFT windowing).
- **Workshop1b**: Loading MIDI files with `pretty_midi`, extracting instrument info, piano rolls, chroma vectors, and pitch class histograms.
- **Workshop1c**: Handling feature dimensionality mismatches when audio files have different lengths. Covers aggregation (mean/variance), 1D/2D interpolation, and normalization with scikit-learn.
- **Workshop2a**: Batch processing a folder of labeled WAV files (kick, snare, cymbal, clap), computing per-file features, organizing them into NumPy arrays, and visualizing with scatter plots.

### Student Notebooks (Untitled*.ipynb)

These notebooks apply workshop techniques to a personal segmented audio dataset. They iterate over WAV files sorted by filename number, compute both scalar features (RMS, spectral centroid, spectral bandwidth, zero crossing rate) and vector features (chroma STFT, mel spectrogram, MFCC, spectral contrast), and plot results. `Untitled1.ipynb` and `Untitled2.ipynb` are variations using different plotting styles (matplotlib seaborn-v0_8 style vs. seaborn sns).

**Note**: The student notebooks reference a local Windows path (`C:/Users/ninoj/OneDrive/Desktop/Segmented Audio/`) that is not included in the repository. These notebooks will not run without that data or a substitute path.

## Technology Stack

- **Language**: Python 3.10 (some notebooks used 3.9)
- **Core Libraries**:
  - `librosa` (0.9.2) — audio loading, feature extraction, spectrogram display
  - `numpy` — array operations, feature organization
  - `scipy` — interpolation (1D and 2D) for feature size equalization
  - `matplotlib` — plotting (waveforms, spectrograms, scatter plots)
  - `scikit-learn` (`sklearn.preprocessing`) — feature normalization
  - `pretty_midi` — MIDI file parsing and feature extraction
  - `mir_eval` — music information retrieval evaluation utilities
  - `seaborn` — used in Untitled2.ipynb for styling
  - `IPython.display` — in-notebook audio playback widgets
- **Environment**: Jupyter Notebook with `ipykernel`

## Key Conventions

### Data Handling
- Audio is loaded at **22050 Hz mono** by default (`sr=22050, mono=True`), except Workshop2a which uses 48000 Hz.
- Block processing uses librosa defaults: **window size 2048 samples, hop length 512 samples**.
- Features from files of different lengths are equalized via: (a) statistical aggregation (mean/variance), (b) 1D/2D interpolation to a target size, or (c) loading a fixed-duration segment (`duration=0.4` in Workshop2a).
- Features are normalized using `sklearn.preprocessing.normalize` before combining heterogeneous features.

### Code Style
- Workshop notebooks use inline comments extensively for pedagogical purposes.
- Each workshop section is numbered and followed by "Follow-up Activities" prompts.
- Librosa's keyword-argument API is preferred (noted as a changelog item in Workshop1c).
- Matplotlib rendering uses `%matplotlib nbagg` (interactive) or `%matplotlib inline`.

### File Naming
- Workshop notebooks follow the pattern: `Workshop{number}{letter} - {Description}.ipynb`
- Student notebooks are unnamed (`Untitled*.ipynb`).
- Audio data files are expected in `./data/examples{N}/` subdirectories (not committed to the repo).

## Working with This Repository

### Running the Workshop Notebooks
1. Install dependencies: `pip install librosa numpy scipy matplotlib scikit-learn pretty_midi mir_eval`
2. Ensure audio data exists in `./data/examples1/`, `./data/examples2/`, and `./data/examples6/` directories (these are not committed).
3. Open notebooks in Jupyter and run cells sequentially.

### Running the Student Notebooks
The `Untitled*.ipynb` notebooks reference a Windows-specific path for audio data. To run them:
1. Update the `path` variable to point to your local audio files.
2. Ensure files follow the naming convention `t{number}.wav` (e.g., `t1.wav`, `t2.wav`).

### Common Issues
- **Missing data directories**: The `./data/` folder and audio files are not in the repo. You need to provide your own audio samples.
- **Hardcoded Windows paths**: Student notebooks use absolute Windows paths that need updating for other environments.
- **librosa API changes**: Some cells may use positional arguments that newer librosa versions deprecate. Use keyword arguments (e.g., `y=signal, sr=sr`) as noted in Workshop1c changelogs.
- **`scipy.interpolate.interp2d` deprecation**: This function is deprecated in newer scipy versions. Consider using `scipy.interpolate.RegularGridInterpolator` as a replacement.

## AI Assistant Guidelines

When working with this codebase:
- Preserve the pedagogical structure (numbered sections, follow-up activities) in workshop notebooks.
- Use keyword arguments for all librosa function calls to ensure forward compatibility.
- Default to `sr=22050, mono=True` for audio loading unless there is a specific reason not to.
- Keep matplotlib plot styling consistent within each notebook (don't mix `nbagg` and `inline`).
- When adding new feature extraction code, follow the existing pattern: compute feature, print shape, plot result.
- Do not commit audio data files (WAV, MIDI) to the repository.
- The large Untitled notebooks contain embedded output data (plots as base64 images), making them 14-25 MB each. Be cautious about re-running cells that generate large outputs.
