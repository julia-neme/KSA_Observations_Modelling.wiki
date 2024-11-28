# Download and install `conda`

Go to the `conda` [website](https://docs.conda.io/projects/conda/en/stable/#install-svg-version-1-1-width-1-0em-height-1-0em-class-sd-octicon-sd-octicon-download-sd-text-primary-viewbox-0-0-16-16-aria-hidden-true-path-fill-rule-evenodd-d-m7-47-10-78a-75-75-0-001-06-0l3-75-3-75a-75-75-0-00-1-06-1-06l8-75-8-44v1-75a-75-75-0-00-1-5-0v6-69l4-78-5-97a-75-75-0-00-1-06-1-06l3-75-3-75zm3-75-13a-75-75-0-000-1-5h8-5a-75-75-0-000-1-5h-8-5z-path-svg), and download the Miniconda installer for macOS:

<p align="center">
<img src="https://github.com/user-attachments/assets/62b83e29-bdbd-4f8d-86bb-5c24fdcd83dd" width="40%"/>
</p>

To install:

1. Go to your Downloads folder and double-click on the downloaded `.pkg` file.
2. Follow the instructions on the screen. If you are unsure about any setting, accept the defaults. You can change them later.
3. When the installation finishes, open a terminal. You can do this by pressing **Command+Space bar** and typing *terminal*. You should see something like the following image (it will say your username and path instead of `IMA-02Q4GU5FVH5:~ weedingb`), but you should have `(base)` at the beginning. This tells you that you’re in your `base` `conda` environment, which is a "skeleton" environment.

<p align="center">
<img src="https://github.com/user-attachments/assets/ff739096-9990-456f-93ab-08a5469b346d" width="80%"/>
</p>

4. Test your installation by typing `conda list`. If `conda` has been installed correctly, a list of installed packages appears:

<p align="center">
<img src="https://github.com/user-attachments/assets/ed493608-99a0-4530-b631-6ee92616c612" width="70%"/>
</p>

# Download and create the python environment

1. Download the `ksa206.yml` file from the `envs/macOS` folder in this repository.

2. In the terminal navigate to your downloads folder:

```console 
cd Downloads/
```

and then create the environment by typing:

```console
conda env create -f ksa205.yml
```

<p align="center">
<img src="https://github.com/user-attachments/assets/80024fb7-8281-41ff-bf08-6d6959833555" width="70%"/>
</p>

If prompted with proceed, type `y` for yes. This step might take a while.

# Download and set up VSCode

The last thing we need is an editor from which to work on. There are many available, but we will use for this course VSCode. From the VSCode [website](https://code.visualstudio.com/), download the installer for macOS:

<p align="center">
<img src="https://github.com/user-attachments/assets/76f56cb8-681f-448f-9982-bca9b3d5010f" width="80%"/>
</p>

To install:

1. Go to your Downloads folder, extract the compressed file and double-click on the downloaded `.pkg` file.
2. Follow the instructions on the screen. If you are unsure about any setting, accept the defaults. You can change them later.

Once the installation is complete, open VSCode. You should see a screen like this:

<p align="center">
<img src="https://github.com/user-attachments/assets/01d0d815-68a8-4dd1-89e5-22a0bef65ff4" width="80%"/>
</p>

1. Click on `"Open Folder"` and open the folder for this course. If you haven't created one, do it - you can name it something like `KSA206`. 
2. Click on new file and select Jupyter Notebook.
3. VSCode will prompt you to install a python extension. Install it (should only take a few seconds). Then, on the Jupyter Notebook, click on "Select kernel" and choose the `ksa206` environment.

<p align="center">
<img src="https://github.com/user-attachments/assets/1fefa062-3689-43c7-b0d5-b967d2d7195e" width="80%"/>
</p>
