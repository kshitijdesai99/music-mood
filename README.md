# Music mood classification

I used 1,873 music clips to classify mood with a convolutional network and a recurrent network with attention. Accuracy fell from 95% on training data to 55% on validation data.

[View the project on my website](https://www.kshitijdesai.com/projects/kaggle-hackathons)

## Approach

I split 1,045 sad and 828 happy clips into 1,498 training and 375 validation clips. Adding noise to copies of the training clips gave me 4,494 training examples.

I extracted 13 Mel-frequency cepstral coefficients from each five-second input. One branch used convolutions to identify local patterns. A bidirectional long short-term memory network used attention to weight different parts of the clip. I combined both outputs to predict mood.

## Results

After 100 epochs, the model achieved a macro F1 score of 0.54 on validation data. The gap between training and validation accuracy showed substantial overfitting.

## Run on Kaggle

Import the notebook into Kaggle. Attach the competition input `classification-of-musical-emotions-of-audio-files`. The notebook reads the training and test clips from separate folders under `/kaggle/input`.
