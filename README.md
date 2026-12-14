# EngageSet-GT

Code for **"EngageSet-GT: A Questionnaire-Labeled Dataset for Predicting Engagement in Virtual Reality from Head
Movement and Eye Tracking"** by Bardia Dehbasti and Naimul Mefraz Khan (SENSE-XR workshop, IEEE AIxVR 2027).

The dataset holds head and eye tracking logs of 21 participants who watched Wellwave's *Subway Sensations*
experience on a Meta Quest Pro, a ten-item engagement questionnaire, and engagement ratings for five 10-second
windows. The notebook builds the model inputs, trains four convolutional networks under 5-fold and
leave-one-subject-out cross-validation, and computes the statistics reported in the paper.

## Data access

The data is not part of this repository. To get access, email Bardia Dehbasti (bardia.dehbasti@torontomu.ca). Access is
subject to the study's ethics approval.

Place the files you receive in `data/`:

```
data/
  questionnaire.csv
  logs/participant_01.csv ... participant_21.csv
```

## Running

A CUDA GPU is required. Use Python 3.10:

```
pip install -r requirements.txt
jupyter notebook engageset_gt.ipynb
```

The results were produced with TensorFlow 2.10.1 on Windows and an NVIDIA RTX 4070 laptop GPU. TensorFlow 2.10
needs CUDA 11.2 and cuDNN 8.1 to use the GPU on Windows.

## Results

`results/paper_results.csv` holds the scores reported in the paper. The notebook writes its own to
`results/results.csv`. A new run will not match them exactly: weight initialization is not fully seeded, GPU
operations are not deterministic, and the order of rows that share a whole-second timestamp depends on the NumPy
build.

## Citation

```bibtex
@inproceedings{dehbasti2027engagesetgt,
  author    = {Dehbasti, Bardia and Khan, Naimul Mefraz},
  title     = {{EngageSet-GT}: A Questionnaire-Labeled Dataset for Predicting Engagement in Virtual Reality
               from Head Movement and Eye Tracking},
  booktitle = {IEEE International Conference on Artificial Intelligence and eXtended and Virtual Reality
               (AIxVR) Workshops},
  year      = {2027}
}
```
