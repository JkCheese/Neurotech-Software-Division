# Build Night 1 - 03/04/2026
Tonight, after getting things set up, we'll work on visualizing and analyzing actual EEG data with Python's libaries.

## Set up environment
Change your working directory with `cd Intro`. Then, we'll initialize a virtual environment (venv) to keep our dependencies clean and separate from any others you might be using or will use in other projects. Finally, we'll install all necessary libraries. We'll discuss some of them in more detail as we continue working with them.

### Windows
```
python -m venv eeg_venv
eeg_venv\Scripts\activate
pip install mne numpy scipy matplotlib scikit-learn pandas
```

### macOS/Linux
```
python3 -m venv eeg_venv
source eeg_venv/bin/activate
pip install mne numpy scipy matplotlib scikit-learn pandas
```