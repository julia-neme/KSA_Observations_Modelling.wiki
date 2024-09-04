# Download and install `conda`

Go to the `conda` [website](https://docs.conda.io/projects/conda/en/stable/#install-svg-version-1-1-width-1-0em-height-1-0em-class-sd-octicon-sd-octicon-download-sd-text-primary-viewbox-0-0-16-16-aria-hidden-true-path-fill-rule-evenodd-d-m7-47-10-78a-75-75-0-001-06-0l3-75-3-75a-75-75-0-00-1-06-1-06l8-75-8-44v1-75a-75-75-0-00-1-5-0v6-69l4-78-5-97a-75-75-0-00-1-06-1-06l3-75-3-75zm3-75-13a-75-75-0-000-1-5h8-5a-75-75-0-000-1-5h-8-5z-path-svg), and download the Miniconda installer for windows:

<p align="center">
<img src="https://github.com/user-attachments/assets/608376c4-4d57-4df8-82f3-c0958547280e" width="50%"/>
</p>

To install:

1. Go to your Downloads folder and double-click on the downloaded `.exe` file.
2. Follow the instructions on the screen. If you are unsure about any setting, accept the defaults. You can change them later.

3. When the installation finishes, from the Start menu, search and open Anaconda Prompt. You should see (base) in the command line prompt. This tells you that you’re in your `base` `conda` environment, which is a "skeleton" environment. Nothing much there. It should look something like this (with your username instead of `jmneme`):

<p align="center">
<img src="https://github.com/user-attachments/assets/f4d1f39e-932e-457d-a95d-401bfb7e17ed" width="50%"/>
</p>

4. Test your installation by typing `conda list`. If `conda` has been installed correctly, a list of installed packages appears:

<p align="center">
<img src="https://github.com/user-attachments/assets/36a4bc8e-1199-4767-9c94-d8f6229ea9ac" width="50%"/>
</p>

# Download and create the python environment

1. Download the `ksa206.yml` file:

<p align="center">
<img src="https://github.com/user-attachments/assets/ea902ba0-7c4a-4d28-8dc3-aae51b70d604" width="50%"/>
</p>

2. In the Anaconda Prompt navigate to your downloads folder:

```console 
cd Downloads/
```

and then create the environment by typing:

```console
conda env create -f ksa206.yml
```

<p align="center">
<img src="https://github.com/user-attachments/assets/43b21827-50f9-4348-b5ba-dd5cc44c6e8e" width="50%"/>
</p>

If prompted with proceed, type `y` for yes. This step might take a while.

# Download and set up VSCode

The last thing we need is an editor from which to work on. There are many available, but we will use for this course VSCode. From the VSCode [website](), download the installer for Windows:

<p align="center">
<img src="https://github.com/user-attachments/assets/2e12a09d-ca80-42aa-b684-6cf81aebb058" width="50%"/>
</p>

To install:

1. Go to your Downloads folder and double-click on the downloaded `.exe` file.
2. Follow the instructions on the screen. If you are unsure about any setting, accept the defaults. You can change them later.

Once the installation is complete, open VSCode. You should see a screen like this:

<p align="center">
<img src="https://github.com/user-attachments/assets/de1b4a24-be55-4e4b-8e8a-25c589c71f48" width="50%"/>
</p>

1. Click on `"Open Folder"` and open the folder for this course. If you haven't created one, do it - you can name it something like `KSA206`. 
2. Click on new file and select Jupyter Notebook.
3. Click on Select Kernel, and select `python interpreter`. VSCode will automatically install the python interpreter, and you will be able to select the `ksa206` environment:

<p align="center">
<img src="https://github.com/user-attachments/assets/c6e51833-53cf-4043-bac9-8fe443551680" width="50%"/>
</p>
