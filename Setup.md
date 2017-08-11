# 1) Frontend (web application)

Serve the frontend folder with your favorite HTTP server. Simply double-clicking index.html may also work. Personally, I recommend this, though:

* Install NodeJS and npm
* Run `npm install -g http-server`
* Navigate to the folder you want to serve
* Run `http-server`

# 2) Backend (Python)
Downloading and installing data science-related python packages manually can be hard and tedious. Anaconda to the rescue! It's basically a bundle that includes python and a number of common python dependencies. It may take a few minutes to download and install.

## Windows

Download and install Anaconda (Python 3.6 version, 64-bit installer): https://www.continuum.io/downloads#windows

Installation notes:
* If you already have Python installed on your system, it is wise to uncheck "Add Anaconda to my PATH environment variable" and "Register Anaconda as my default python 3.6". The following instructions assume that these two options have been unchecked.
* You probably don't need Anaconda Cloud

Start "Anaconda Prompt" and run

`conda install scipy scikit-learn`

Check your installation by running `python -c "import sklearn"`. If no error appears, the installation should be fine. If it outputs "Using TensorFlow backend.", that's okay.

## Ubuntu

https://docs.continuum.io/anaconda/install-linux

`conda install scipy scikit-learn`

## Setting up your IDE
It's a good idea to tell your integrated development environment (IDE) which Python interpreter you're using, so it can run Python scripts in the correct environment and be smart about coding assistance features such as code completion.

More info: https://docs.continuum.io/anaconda/ide_integration

# Moving on
When you're all set up, move on to the `Getting started` page to start toying around