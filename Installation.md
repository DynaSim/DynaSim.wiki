### Installing DynaSim is VERY easy! Just follow these steps:

1. ### Install Matlab or GNU Octave.
    - [Matlab installation.](https://www.mathworks.com/support/install-matlab.html)
        - Many schools provide free access to matlab either in computer labs and/or for personal computers.
        - Matlab also sells a [heavily discounted version for students](https://www.mathworks.com/academia/student_version.html).
        - If are affiliated with Boston University, you can [download MATLAB for free](http://www.bu.edu/tech/services/cccs/desktop/distribution/mathsci/matlab/).
    - [Octave installation.](https://wiki.octave.org/Category:Installation)
      - Octave is free and [open-source](https://en.wikipedia.org/wiki/Open-source_software), and uses a syntax very similar to Matlab such that most code is interchangeable.
2. ### Download the DynaSim toolbox.
    Choose one of the following methods:
    - _Beginner_: [Zip download](https://github.com/DynaSim/DynaSim/archive/master.zip) (provides current version, but requires manual updates).
      - To update, re-download the zip file and overwrite your `DynaSim-master` directory. Be sure to backup any content in the `models` folder, copying it back to `DynaSim-master` after overwriting.
    - _Intermediate_: [GitHub Desktop](https://desktop.github.com/) (provides a graphical interface for simpler updating).
      - Get started [here](https://help.github.com/desktop/guides/getting-started-with-github-desktop/).
    - _Advanced_: [`git clone`](https://git-scm.com/docs/git-clone) (provides a command-line interface for automatic updating and power user features; this is recommended for developers).
      - If using Git on the Mac/Linux command line (aka Terminal), you can [clone](https://help.github.com/articles/cloning-a-repository/) the DynaSim code using this command:
          `git clone https://github.com/dynasim/dynasim.git`.
      - To download updates using git, run the command `git pull` from inside the DynaSim directory.
      - More help can be found [here](https://help.github.com/).
1. ### Add the DynaSim toolbox to your [Matlab path](https://www.mathworks.com/help/matlab/matlab_env/what-is-the-matlab-search-path.html).
    Choose one of the following methods:
    - _From the Matlab Command Window_ type these 2 commands:
      - [`addpath`](https://www.mathworks.com/help/matlab/ref/addpath.html)`(`[`genpath`](https://www.mathworks.com/help/matlab/ref/genpath.html)`('YOUR/PATH/TO/DynaSim'))`
      - [`savepath`](https://www.mathworks.com/help/matlab/ref/savepath.html?searchHighlight=savepath&s_tid=doc_srchtitle)
      - This must be done every time you start Matlab.
    - _Using [`startup.m`](https://www.mathworks.com/help/matlab/matlab_env/startup-options.html#brlkmbe-1)_:
      - If not already present, create a file named `startup.m` in your `Documents/MATLAB` folder
      - Add this line to the `startup.m` file:
        `addpath(genpath(fullfile('your', 'custom', 'path', 'to', 'DynaSim')))`.
        - Example: If one downloads the DynaSim code to `/home/wgibson/Documents/DynaSim`, then one would add either of the following to the `startup.m` file:
            `addpath(genpath(fullfile('home', 'wgibson', 'Documents', 'DynaSim')))`
            `addpath(genpath('/home/wgibson/Documents/DynaSim'))`
        - **IMPORTANT**: Make sure that your startup file _DOES NOT_ change the current directory (i.e., no uses of `cd` to change directory). This helps prevent problems during submission of batch jobs on a cluster.
      - This needs to be done only once, and then Matlab will use `startup.m` to find DynaSim each time it starts.
    - More help with adding paths can be found [here](https://www.mathworks.com/help/matlab/matlab_env/add-remove-or-reorder-folders-on-the-search-path.html).

### These same instructions are valid for both your local computer and for Linux clusters.

&rarr; [Getting started tutorial](https://github.com/DynaSim/DynaSim/wiki/DynaSim-Getting-Started-Tutorial)