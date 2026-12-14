# Yoonji Lee

Undergraduate student in Convergence Security at Hansei University, South Korea. I have applied to transfer to Computer Engineering (decision pending) and am preparing for graduate study in brain engineering.

My interest began with psychology and moved to how the brain works. I now want to decode human intention and state from neural signals, for use in medicine, rehabilitation and the control of external devices.

**Research interests:** brain-computer interfaces, neural decoding, EEG signal analysis, adaptation to individual differences, reliable human-computer interaction

## Selected projects

### 1. [NeuroCursor EEG](https://github.com/serinacode/neurocursor-eeg): motor imagery decoding and confidence-aware message choice

Individual project · Python, MNE, scikit-learn, PyTorch · Recorded public EEG from 95 healthy volunteers, offline

- Compared CSP+LDA, FBCSP, a tangent-space classifier and EEGNet on people not seen in training; no model was clearly better (balanced accuracy 62.1–63.0%)
- Aligning each person's signals without labels raised balanced accuracy on new people from **62.1% to 67.6%**
- Calibrated the decoder's probabilities and built a replay prototype that holds uncertain choices and asks for confirmation. Wrong messages fell from 65% to 12%, at the cost of fewer correct messages (35% to 27%) and more time (25 to 71 s)
- Eye movement could not be excluded, and nothing was tested in real time or with patients

### 2. [NeuroCursor](https://github.com/serinacode/neuro-cursor): simulated neural decoding for cursor control

Individual course project · JavaScript · [Live demo](https://serinacode.github.io/neuro-cursor/)

- Browser-based BCI simulator with cosine-tuned neurons, Poisson spiking and a ridge-regression velocity decoder
- Mean correlation of r = 0.935 between simulated and decoded velocity with 32 simulated electrodes (200 repetitions, no pointer correction)
- Uses simulated spikes only, with no real neural recordings

### 3. [Webcam-based online exam monitoring](https://github.com/stud-limjiwon/perfume): eye-movement metrics

Three-person team project · Python · Repository owned by a teammate

**My contribution:** auxiliary eye-movement analysis modules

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

## Research Experience

### Supervised EEG research

In progress and unpublished, supervised by a faculty member. Details are not public.

### Student research paper: The Mediating Effect of Security Nudges on Insider Technology Leakage

June–September 2026 · Second of three student authors · Submitted to an industrial security paper competition (not a journal publication)

A scenario-based quantitative study using a structured questionnaire, conducted with two co-authors.

**My contribution**

- **Study design:** led topic selection, research design, hypothesis development and questionnaire design
- **Theoretical background:** led the literature-based background section
- **Data collection:** collaborated with co-authors to distribute questionnaires, recruit 120 respondents and collect survey responses
- **Statistical analysis:** independently conducted data preparation, reliability analysis, PCA with varimax rotation, correlation analysis, hierarchical regression and bootstrap mediation analysis
- **Manuscript:** led manuscript revisions

**Team contribution.** My co-authors contributed to the literature review, questionnaire development, questionnaire distribution and participant recruitment.

**Tools.** Python (pandas, SciPy, statsmodels, factor_analyzer)

The full manuscript is not publicly available, as this is an unpublished collaborative research project.

### Faculty-Led Research Experience

- Reviewed and classified a total of 6,175 research records in structured spreadsheets, following a predefined coding procedure
- Documented the rationale for individual classification decisions
- Reviewed and revised coded records to improve consistency

The research topic, data, detailed procedures and results are confidential.

## Other repository

- [brain-data-analysis](https://github.com/serinacode/brain-data-analysis): a small exploratory analysis of public EEG with MNE-Python. It is not an independent research study

## Tools

Python (MNE, NumPy, pandas, SciPy, statsmodels, scikit-learn, PyTorch), JavaScript, Git. I used AI tools to assist with coding and data analysis in my projects and the student paper. The repositories I own describe their role.
