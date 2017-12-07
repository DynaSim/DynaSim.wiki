Installing DynaSim is VERY easy! Just follow these steps:

1. Install Matlab or GNU Octave.
    - [Matlab install help](https://www.mathworks.com/support/install-matlab.html)
    - [Octave install help](https://wiki.octave.org/Category:Installation)
1. Download the DynaSim toolbox using either:
    - [Zip download](https://github.com/DynaSim/DynaSim/archive/master.zip) (provides current version, but requires manual updates)
      - To update, redownload the zip file and overwrite the dynasim directory. Be sure to backup the `model/personal` first and then copy it back after overwriting the directory.
    - [Git clone](https://github.com/DynaSim/DynaSim.git) (provides an interface for simpler updating)
      - [Help with using Git and Github](https://help.github.com/)
      - If using Git on the Mac/Linux command line (aka Terminal), run the command
        `git clone https://github.com/dynasim/dynasim.git`
        - [Additional info on git clone](https://help.github.com/articles/cloning-a-repository/)
      - For updates using git, run the command `git pull` from inside the DynaSim directory.
      - Alternatively, you can also use [GitHub Desktop](https://desktop.github.com/)
        - [Getting Started with Github Desktop](https://help.github.com/desktop/guides/getting-started-with-github-desktop/)
1. Add the DynaSim toolbox to your [Matlab path](https://www.mathworks.com/help/matlab/matlab_env/what-is-the-matlab-search-path.html):
    - [How to change folders on the matlab search path](https://www.mathworks.com/help/matlab/matlab_env/add-remove-or-reorder-folders-on-the-search-path.html)
    - _Option 1_: from the Matlab Command Window type these 2 commands
      - [`addpath`](https://www.mathworks.com/help/matlab/ref/addpath.html)`(genpath('YOUR/PATH/TO/DynaSim'))`
      - [`savepath`](https://www.mathworks.com/help/matlab/ref/savepath.html?searchHighlight=savepath&s_tid=doc_srchtitle)
    - _Option 2_: using [`startup.m`](https://www.mathworks.com/help/matlab/matlab_env/startup-options.html#brlkmbe-1):
      - If not already present, create a file named `startup.m` in your `Documents/MATLAB` folder
      - Add this line to the `startup.m` file: `addpath(genpath(fullfile('your', 'custom', 'path', 'to', 'DynaSim')))`.
        - Example: If one downloads the DynaSim code to `/home/jsmith/Documents/DynaSim`, then one would add the following to the `startup.m` file:
          - `addpath(genpath(fullfile('/home/jsmith/Documents/DynaSim')`
        - **IMPORTANT**: Make sure that your startup file _DOES NOT_ change the current directory (i.e., no uses of `cd` to change directory). This helps prevent problems during submission of batch jobs on a cluster.

## Using custom Models and Mechanisms
If you want to use your own models/mechanisms, you may put them inside the `models/personal` folder inside the DynaSim folder, or inside any folder on the [MATLAB path](https://www.mathworks.com/help/matlab/matlab_env/what-is-the-matlab-search-path.html).

_Recommended Practice_: store copies of all files for a given model in a single directory and execute calls to `dsSimulate` from that working directory. If the model contains many files and the files are located in a folder hierarchy, use one of the techniques above for adding the toolbox to the matlab path to add your model folder to the path.

Alternatively, on Linux and Mac OS, one can make a symbolic link using `ln -s source target` and store the files elsewhere. This is useful if one's models are stored inside of a separate git repository.

That's it! This should work identically on your local computer AND linux clusters.

Comments from Reviewer 3 (Q6):
The online documentation needs more thorough steps in its instructions. For example: The manuscript describes DynaSim as a tool for experimentalists, too, and the installation procedure even describes how to install MATLAB for people who do not already use it. Given those constraints, I have different expectations for the online documentation than what I found. Steps such as these should also be added:
4. At the command line, enter "dynasim" and wait for the GUI (shown in Figure X) to appear, or enter any of the code from the figures to generate the associated results graphic. If the GUI appears offset from your screen, hover the cursor over the edge of the GUI and double-click to reposition the GUI on your computer screen.
Note: if you have chosen to open the GUI but then decide to enter code in the command line, preface the "plot" commands with "figure;" to prevent the results from displaying over various sections of the GUI (usually wherever you last clicked on the GUI).
