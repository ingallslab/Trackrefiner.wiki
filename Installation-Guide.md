To ensure a hassle-free setup and prevent potential conflicts with other tools, it is recommended to create an isolated environment for TrackRefiner. 

Here's how you can set it up:

## Create a Conda Environment (optional but recommended)
Create a new environment named Trackrefiner by running the following command in your terminal:
```
conda create -n Trackrefiner
conda activate Trackrefiner
```


## Option 1: Install via pip (Recommended)
You can install TrackRefiner directly using pip:

```
pip install TrackRefiner
```

## Option 2: Install from Source
TrackRefiner can also be installed from source by following these steps:

### Clone the TrackRefiner Repository
Use the Git command to clone the TrackRefiner repository to your local machine:

```
git clone https://github.com/ingallslab/Trackrefiner.git
```

### Install TrackRefiner
Navigate to the directory containing the cloned repository. Then, install TrackRefiner and its dependencies in editable mode using:

```
cd Trackrefiner
pip install -e .
```

### Dependencies
TrackRefiner relies on the following libraries:
- Numpy (version 1.26.4)
- Scipy
- Pandas (version ≥ 2.2.2)
- Scikit-learn
- Matplotlib
- OpenCV-python
- Scikit-image
- Psutil
- Seaborn
- PyQt5
