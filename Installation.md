Installing DynaSim is VERY easy! Just follow these steps:

1. Install Matlab or GNU Octave.
    - [Matlab install help](https://www.mathworks.com/support/install-matlab.html)
        - Many schools provide free access to matlab either in computer labs and/or for personal computers.
        - Matlab also sells a [heavily discounted version for students](https://www.mathworks.com/academia/student_version.html)
        - If are affiliated with Boston University, you can [download MATLAB for free](http://www.bu.edu/tech/services/cccs/desktop/distribution/mathsci/matlab/)
    - [Octave install help](https://wiki.octave.org/Category:Installation)
      - Octave is free and [open-source](https://en.wikipedia.org/wiki/Open-source_software), and uses a syntax very similar to matlab such that most code is interchangeable.
1. Download the DynaSim toolbox using either:
    - [Zip download](https://github.com/DynaSim/DynaSim/archive/master.zip) (provides current version, but requires manual updates)
      - To update, redownload the zip file and overwrite the dynasim directory. Be sure to backup the `model/personal` first and then copy it back after overwriting the directory.
    - [`git clone`](https://git-scm.com/docs/git-clone) (provides an interface for simpler updating)
      - [Help with using Git and Github](https://help.github.com/)
      - If using Git on the Mac/Linux command line (aka Terminal), you can "clone" the DynaSim code ([see here for what that means](https://help.github.com/articles/cloning-a-repository/)) using this command:

          `git clone https://github.com/dynasim/dynasim.git`

      - To download updates using git, run the command `git pull` from inside the DynaSim directory.
      - Alternatively, you can also use [GitHub Desktop](https://desktop.github.com/). See [here for a guide](https://help.github.com/desktop/guides/getting-started-with-github-desktop/).
1. Add the DynaSim toolbox to your [Matlab path](https://www.mathworks.com/help/matlab/matlab_env/what-is-the-matlab-search-path.html):
    - [How to change folders on the matlab search path](https://www.mathworks.com/help/matlab/matlab_env/add-remove-or-reorder-folders-on-the-search-path.html)
    - _Option 1_: from the Matlab Command Window type these 2 commands
      - [`addpath`](https://www.mathworks.com/help/matlab/ref/addpath.html)`(genpath('YOUR/PATH/TO/DynaSim'))`
      - [`savepath`](https://www.mathworks.com/help/matlab/ref/savepath.html?searchHighlight=savepath&s_tid=doc_srchtitle)
    - _Option 2_: using [`startup.m`](https://www.mathworks.com/help/matlab/matlab_env/startup-options.html#brlkmbe-1):
      - If not already present, create a file named `startup.m` in your `Documents/MATLAB` folder
      - Add this line to the `startup.m` file:

        `addpath(genpath(fullfile('your', 'custom', 'path', 'to', 'DynaSim')))`.

        - Example: If one downloads the DynaSim code to `/home/jsmith/Documents/DynaSim`, then one would add the following to the `startup.m` file:

            `addpath(genpath(fullfile('/home/jsmith/Documents/DynaSim')))`

        - **IMPORTANT**: Make sure that your startup file _DOES NOT_ change the current directory (i.e., no uses of `cd` to change directory). This helps prevent problems during submission of batch jobs on a cluster.
1. To use the [DynaSim Graphical Interface (GUI)](https://github.com/DynaSim/DynaSim/wiki/DynaSim-Getting-Started-Tutorial#graphical-interface): in the MATLAB Command Window, enter `dynasim` and wait for the GUI to appear. To use the DynaSim toolbox from the command line, enter any of the code from the DynaSim paper figures or the [Getting started tutorial](https://github.com/DynaSim/DynaSim/wiki/DynaSim-Getting-Started-Tutorial) to generate the associated graphics.

These same instructions are valid for your local computer and linux clusters.

&rarr; [Getting started tutorial](https://github.com/DynaSim/DynaSim/wiki/DynaSim-Getting-Started-Tutorial)