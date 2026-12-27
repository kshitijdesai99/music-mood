# Music mood classification

I trained a PyTorch model to classify music clips as happy or sad.

[View the notebook](music-mood.ipynb) · [Open the original on Kaggle](https://www.kaggle.com/code/kshitijdesai/public-audio-hackathon-iisc-pytorch)

## How it works

Convolutional layers pick up patterns in the audio. A bidirectional recurrent layer uses the sequence of those patterns to predict the mood of the clip.

## Run on Kaggle

Import [the notebook](music-mood.ipynb) into Kaggle. Attach the competition input `classification-of-musical-emotions-of-audio-files`. The notebook reads the training and test clips from separate folders under `/kaggle/input`.
