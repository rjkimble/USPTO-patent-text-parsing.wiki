# ENVIRONMENT
This file provides a simple process for installing a suitable environment for running the software. To that end, we start by creating a virtual environment using Anaconda:

## Create a virtual environment:
We will call this virtual environment pt_demo and create it using Python 3.11. The command to do so follows -- it assumes that Anaconda has been installed and configured on the host computer:

```
% conda create --name pt_demo python=3.11
```
## Activate the virtual environment:
```
% conda activate pt_demo
```
## Install some necessary packages:
```
% conda install beautifulsoup4 nltk
```
## Download nltk resources:
```
% python
Python 3.11.14 (main, Oct 21 2025, 18:27:30) [Clang 20.1.8 ] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> nltk.download('popular')
>>> nltk.download('punkt_tab')
>>> exit()
```

