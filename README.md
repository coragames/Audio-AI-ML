# Audio AI/ML Projects

## Welcome to my Audio AI/ML Projects repository!

### This repository contains hands-on projects and experiments focused on Audio Artificial Intelligence (AI), Machine Learning (ML), Deep Learning, and Digital Signal Processing.

It explores audio analysis, dataset handling, preprocessing, streaming, audio classification, and automatic speech recognition using Python and popular AI/ML libraries.

## Projects
#### 1. Audio Analysis

Exploring audio signal processing and visualization techniques using Librosa, NumPy, and Matplotlib.

Topics covered:

Loading and analyzing audio files.
Audio waveform visualization (Time Domain).
Discrete Fourier Transform (DFT).
Hann window function and spectral leakage.
Amplitude spectrum and frequency analysis.
Short-Time Fourier Transform (STFT).
Spectrogram visualization.
Mel-Spectrogram extraction and visualization.

#### 2. Audio Dataset

Exploring audio datasets using the Hugging Face Datasets library.

Topics covered:

Loading the MINDS-14 audio dataset.
Exploring audio samples and dataset features.
Understanding intent classification labels.
Converting numerical labels into readable text.
Removing unnecessary dataset columns.
Playing audio samples using Gradio.
Visualizing audio waveforms.

#### 3. Preprocessing Audio Datasets

Learning how to prepare audio datasets for machine learning and deep learning applications.

Topics covered:

Loading and processing audio datasets.
Resampling audio to 16 kHz.
Filtering audio based on duration.
Extracting audio features using Whisper.
Applying preprocessing using the map() function.
Visualizing extracted Mel-Spectrogram features.
Loading the Whisper processor.

#### 4. Streaming Datasets

Exploring large-scale audio datasets using streaming functionality in Hugging Face Datasets.

Topics covered:

Loading the GigaSpeech dataset.
Hugging Face authentication.
Understanding dataset streaming.
Accessing individual examples using iterators.
Retrieving multiple examples using the take() method.
Working with datasets without downloading the entire dataset.

#### 5. Audio Classification

Implementing audio classification using pre-trained transformer-based models.

Topics covered:

Loading the MINDS-14 Australian English dataset.
Audio resampling to 16 kHz.
Using the XLS-R pre-trained model.
Predicting speech intent categories.
Converting numerical intent IDs into readable labels.

Model: anton-l/xtreme_s_xlsr_300m_minds14

#### 6. Automatic Speech Recognition (ASR)

Exploring automatic speech recognition using pre-trained Wav2Vec2 models.

Topics covered:

Loading the MINDS-14 German dataset.
Audio resampling to 16 kHz.
Implementing speech-to-text conversion.
Using the Wav2Vec2 model for German speech recognition.
Generating speech transcriptions.
Exploring reference English transcriptions.

Model: maxidl/wav2vec2-large-xlsr-german

### Technologies and Libraries
Technology	Purpose
Python	Programming language
NumPy	Numerical computations
Librosa	Audio processing and analysis
Matplotlib	Data visualization
PyTorch	Deep learning framework
Hugging Face Datasets	Audio dataset loading and processing
Hugging Face Transformers	Pre-trained AI models
Hugging Face Hub	Model and dataset access
Gradio	Interactive audio applications
SoundFile	Audio file handling
TorchCodec	Audio decoding support

### Learning Objectives
Understand audio signal processing fundamentals.
Explore audio datasets and preprocessing techniques.
Learn frequency-domain and time-frequency analysis.
Understand waveform, spectrogram, and Mel-Spectrogram representations.
Implement speech recognition and audio classification.
Experiment with pre-trained transformer-based audio models.
Develop practical AI/ML applications for audio processing.

### Future Projects

More projects will be added as I continue exploring Audio AI/ML, including:

Speaker Recognition.
Speech Emotion Recognition.
Noise Reduction and Audio Enhancement.
Audio Event Detection.
Music Classification.
Audio Generation.
Fine-tuning Speech Recognition Models.

### Contributions

Suggestions, feedback, and contributions are welcome!

### Acknowledgements
Hugging Face
MINDS-14 Dataset
GigaSpeech Dataset
OpenAI Whisper
Librosa

Exploring the world of Audio AI/ML, one project at a time! 🎧🚀
