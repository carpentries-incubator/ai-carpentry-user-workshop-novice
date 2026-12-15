---
title: Setup for Python workshops
---

## Install Python and Positron

Python and Positron are two separate pieces of software: 

* **Python** is a programming language and software used to run code written in Python.
* **Positron** is an integrated development environment (IDE) that makes using Python easier. 
  In this course we use Positron to interact with Python. 
  
If you don't already have Python and Positron installed, follow the instructions for your operating system below.
You have to install Python before you install Positron. 

### Install Python with Miniforge
We will install Python using **Miniforge**, a minimal installer that gives you Python together with `conda`, a tool for installing 
packages and managing projects.
This is a good choice for research computing: it keeps your setup tidy and makes it easy to add more packages later.

Download the installer for your operating system from the [Miniforge releases page](https://github.com/conda-forge/miniforge/releas
es/latest), then follow the steps for your system below.


::::::::::::::::: tab

### Windows

1. Download **`Miniforge3-Windows-x86_64.exe`**.
2. Double-click the downloaded file and follow the prompts, accepting the default options.
3. When installation finishes, open the **Miniforge Prompt** from the Start menu.
   This is a command line with `conda` ready to use.
   Close the prompt again by typing `exit` and pressing <kbd>Enter</kbd>.

### macOS

1. Download the installer that matches your Mac:
   - **Apple Silicon** (M1/M2/M3/M4): `Miniforge3-MacOSX-arm64.sh`
   - **Intel**: `Miniforge3-MacOSX-x86_64.sh`

   (If you are not sure, click the Apple menu → **About This Mac** and look at the "Chip" or "Processor" line.)
2. Open the **Terminal** application and run the installer by typing `bash ` (with a trailing space) and then dragging the downloaded file into the Terminal window, so the command looks something like:

   ```bash
   bash ~/Downloads/Miniforge3-MacOSX-arm64.sh
   ```

3. Press <kbd>Enter</kbd> and follow the prompts, accepting the defaults. 
   When it finishes, close and reopen Terminal, then type `exit` and press <kbd>Enter</kbd> again.


### Linux

1. Download the installer for your architecture (usually `Miniforge3-Linux-x86_64.sh`).
2. Open a terminal and run it, for example:

   ```bash
   bash ~/Downloads/Miniforge3-Linux-x86_64.sh
   ```

3. Follow the prompts, accepting the defaults. 
   When it finishes, close and reopen the terminal, then type `exit` and press <kbd>Enter</kbd> again.

::::::::::::::::

## 2. Install Positron

1. Go to the [Positron download page](https://positron.posit.co/download.html).
2. Download the installer for your operating system (Windows, macOS, or Linux).
3. Run the installer and follow the prompts, just as you would for any other application.

You can open Positron to check it starts up.
If it asks you to choose a Python interpreter, you can pick your Miniforge installation for now (it will have a label containing `miniforge3`).

## 4. Create a project environment and install the packages

An **environment** is a self-contained Python setup for a particular project, with its own copy of Python and its own packages.
Keeping each project in its own environment stops the packages for one project from interfering with another, and it is good practice to get into early.

### Open the project folder

In Positron, choose **File → Open Folder…** and select the example-files folder you downloaded earlier.
(If you do not yet have this folder saved on your system, follow [the instructions on the general setup page](./learners/setup.md#download-example-files).)
Positron will open it as your project.

### Create a conda environment

1. Open the **Command Palette** with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> (Windows/Linux) or <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> (macOS).
2. Start typing `Python: Create Environment` and select it when it appears.
3. Choose **Conda** from the list of environment types.
4. When prompted, choose a Python version (any recent version offered, such as Python 3.12, is fine).

Positron will create a new environment and store the relevant files inside your project folder.
You may need to wait a few minutes for this step to complete.
Afterwards, the new environment will be automatically selected for use in your Positron session when working in this folder.

You can see which environment is active, and switch between environments, using the **interpreter picker** at the top of the window.

<!-- FIXME add screenshot of the interpreter picker in Positron's GUI-->

The Miniforge "base" environment should also appear there, but we will keep working in the example-files environment.

### Install the required packages

We need three packages:

- `pandas` and `seaborn`, which we use throughout the lesson, and
- `ipykernel`, which is what lets Positron run Python interactively in its **Console**.

Positron may offer to install `ipykernel` for you automatically when you first open the Console or create the environment.
If it does, accept. 
Otherwise, install it along with the others as below.

1. Open the **Packages pane**: click the **Packages** icon in the Activity Bar on the left, or open the Command Palette and run `View: Packages`.
2. Click **Install Package** in the pane's action bar.
3. Type `pandas`, select it from the results, and install it.
4. Do the same for `seaborn` and for `ipykernel`.

::::::::::::::::::::::::::::::::::::::::: callout

### If the Packages pane doesn't work

If you have any trouble with the Packages pane, you can install the packages another way: open a terminal in Positron (**Terminal → New Terminal**) and run `conda install pandas seaborn ipykernel`.

:::::::::::::::::::::::::::::::::::::::::::::::::::

### Check that it worked

To confirm everything is set up, type the following into the Positron **Console** (make sure that you have the _Console_ tab selected in the pane at the bottom of the window) and press <kbd>Enter</kbd>:

```python
import pandas
import seaborn
print("Success!")
```

If you see `Success!` with no error messages, you are ready to go.
If you see an error, make a note of it and contact your instructor.
