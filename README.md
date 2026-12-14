# Yoonji Lee

Undergraduate student in Convergence Security at Hansei University, South Korea. I have applied to transfer to Computer Engineering (decision pending) and am preparing for graduate study in brain engineering.

**Research interests:** brain-computer interfaces, neural decoding, EEG signal analysis, human-computer interaction

## Selected projects

### 1. [NeuroCursor](https://github.com/serinacode/neuro-cursor): simulated neural decoding for cursor control

Individual course project · JavaScript · [Live demo](https://serinacode.github.io/neuro-cursor/)

- Browser-based BCI simulator with cosine-tuned neurons, Poisson spiking and a ridge-regression velocity decoder
- Mean correlation of r = 0.935 between simulated and decoded velocity with 32 simulated electrodes (200 repetitions, no pointer correction)
- Uses simulated spikes only, with no real neural recordings

### 2. [Occipital Alpha Power in Resting-State EEG](https://github.com/serinacode/brain-data-analysis): basic analysis of real EEG

Individual project · Python, MNE, FOOOF

- Compares eyes-closed and eyes-open rest in public MPI-LEMON recordings using 4-second epochs, Welch spectra, band power and spectral modeling
- Alpha power was 5.79 ± 2.00 dB higher with eyes closed (mean ± SD, five participants)
- Exploratory and descriptive only, with no statistical generalization or clinical interpretation

### 3. [Webcam-based online exam monitoring](https://github.com/stud-limjiwon/perfume): eye-movement metrics

Three-person team project · Python · Repository owned by a teammate

**My contribution:** auxiliary eye-movement analysis modules, developed with AI coding assistance

- [`oculomotor.py`](https://github.com/stud-limjiwon/perfume/blob/main/src/oculomotor.py): blink detection, Kalman gaze smoothing, fixation and saccade detection, head-pose estimation and a two-state HMM
- [`neuro_metrics.py`](https://github.com/stud-limjiwon/perfume/blob/main/src/neuro_metrics.py): ridge-based gaze mapping, gaze entropy and PERCLOS
- Unit tests and documentation of the methods and their limitations

A teammate revised and integrated these modules in [commit `c4fac4d`](https://github.com/stud-limjiwon/perfume/commit/c4fac4d), which credits me as co-author. In the web service, the metrics are reference information for supervisors. The HMM and gaze mapping are not used in its decisions. Teammates developed the core monitoring system.

### 4. [HatchMind](https://github.com/jinha381/Abraxas): neuron visualization for a hackathon project

Team project · Three.js · Repository owned by a teammate

**My contribution:** neuroscience explanation and visualization only ([materials](https://github.com/jinha381/Abraxas/tree/main/docs/neurovision))

- Rendered fruit-fly neuron morphology from FlyWire SWC files in 3D and produced a short demonstration video
- Wrote explanatory material on the olfactory learning circuit

The neuron shapes come from real anatomical data. The activity shown is illustrative, not recorded. Teammates developed the smart contracts and the game.

## Research experience

- **EEG research:** in progress. Details are not public.
- **Survey study on insider technology leakage (2026):** co-authored student paper submitted to an industrial security paper competition. I led the study design and was responsible for the survey data analysis (N = 106), including reliability analysis, hierarchical regression and bootstrap mediation analysis in Python.
- **Content analysis for a faculty-led study:** classified collected data for research on online child and youth protection. Materials and results are confidential.

## Tools

Python (MNE, NumPy, pandas, statsmodels), JavaScript, Git. I use AI coding tools in my projects and describe their role in the repositories I own.
