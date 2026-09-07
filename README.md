# Voice-Based Speech Denoising with Avatar Selection (MATLAB)

## Problem Statement
Voice recordings captured in real-world conditions (a laptop mic, a noisy room) are degraded by background noise, which hurts anything downstream that depends on clean audio — playback quality, feature extraction, or voice-driven interfaces. This project builds a MATLAB GUI that records a voice sample, analyzes it, and produces a denoised version of the recording.

## What This Project Does
- **Records** a short voice sample directly from the microphone.
- **Extracts features** from the recording using mel-cepstral analysis (via the VOICEBOX toolbox), and displays summary statistics (mean, std, min, max, range) in the GUI.
- **Denoises the audio** using a full STFT -> spectral-gain -> ISTFT pipeline, and saves both the noisy and the denoised `.wav` files.
- **Displays a face avatar**: based on a simple threshold on the extracted voice statistic, the GUI selects one of five pre-rendered avatar images from a small bundled image set (`databse.mat`) as a lightweight visual response to the analysis. This is a rule-based lookup, not a trained model — it does not reconstruct or recognize an actual face from the voice.

## Approach
- **STFT (`HNN.m`):** Frames the signal with a Hanning window and computes the short-time Fourier transform.
- **Denoising gain (`HNN_ANALYSIS.m`):** Implements the Ephraim & Malah (1984) MMSE short-time spectral amplitude (STSA) estimator — computes a priori/a posteriori SNR per frequency bin per frame and derives a Bessel-function-based spectral gain, which is the classical statistical approach to speech enhancement (not a neural network, despite the "NN" in the filenames).
- **Inverse STFT (`IHNN.m`):** Reconstructs the time-domain denoised signal from the gain-modified spectrum via overlap-add.
- **GUI (`Deep_Audio.m` / `Deep_Audio.fig`):** A MATLAB GUIDE app that wires recording, analysis, denoising, and playback together into one window.

## Tech Stack
MATLAB, [VOICEBOX](http://www.ee.ic.ac.uk/hp/staff/dmb/voicebox/voicebox.html) speech processing toolbox (external dependency, not bundled), MATLAB GUIDE for the UI.

## How to Run
1. Clone the repository.
2. Download the [VOICEBOX toolbox](http://www.ee.ic.ac.uk/hp/staff/dmb/voicebox/voicebox.html) and place it in a `voicebox/` folder alongside the `.m` files (or add it to your MATLAB path).
3. Open `Deep_Audio.m` in MATLAB (R2020a or later recommended) and run it — this launches the GUI defined in `Deep_Audio.fig`.
4. In the GUI: record or load an audio file, run the analysis, then run the denoising step to produce and save the estimated (denoised) audio.

## Limitations
- The "face" component is a 5-image lookup table selected by a simple threshold, not a generative or learned mapping from voice to face — the README previously overstated this as neural-network-based face reconstruction, which it is not.
- VOICEBOX is a required external dependency and is not included due to licensing/size.
