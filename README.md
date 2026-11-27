# Task 2 – Emotion Recognition from Speech

Recognise human emotions (neutral, calm, happy, sad, angry, fearful, disgust, surprised) from speech.

- **Dataset:** RAVDESS speech – 1,440 clips, 24 actors, 8 emotions (downloaded automatically from Zenodo)
- **Features:** 40 MFCCs per clip (3 s, 22.05 kHz) extracted with librosa
- **Augmentation:** background noise + pitch shift (training set only)
- **Models:** 2D CNN (MFCC as an image) and Bidirectional LSTM (MFCC as a time sequence)
- **Evaluation:** accuracy, classification report, confusion matrices, training curves
- **Bonus:** `predict_emotion(path)` predicts the emotion of any `.wav` file

**Run:** open `speech_emotion_recognition.ipynb` in **Google Colab**, set `Runtime → Change runtime type → GPU`, then `Runtime → Run all`. Feature extraction takes a few minutes.
