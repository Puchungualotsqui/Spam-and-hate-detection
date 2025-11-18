# Spam or Hate Speech Detection

This project trains a text classification model that detects whether a message is Spam, Hate Speech, or Neither.
It combines two datasets:

1. hate_speech.csv
 Contains tweets labeled as hate speech, offensive language, or neither.

2. spam.csv
Contains SMS messages labeled as spam or ham.

Both datasets are merged into a single dataset with three final classes:

- spam

- hate_speech

- neither

The model is trained using a pretrained DistilBERT model from Hugging Face.
It is fine-tuned for multiclass classification.
