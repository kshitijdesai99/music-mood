# Music mood classification

I trained a PyTorch model to classify music clips as happy or sad.

[View the project on my website](https://www.kshitijdesai.com/projects/kaggle-hackathons)

## How it works

Convolutional layers pick up patterns in the audio. A bidirectional recurrent layer uses the sequence of those patterns to predict the mood of the clip.

## Run on Kaggle

Import the notebook into Kaggle. Attach the competition input `classification-of-musical-emotions-of-audio-files`. The notebook reads the training and test clips from separate folders under `/kaggle/input`.
