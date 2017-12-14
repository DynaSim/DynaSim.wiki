- How do I automate logging into the cluster?
  - Use expect in BASH:
    - http://sharadchhetri.com/2010/12/07/how-to-use-expect-in-bash-script/
    - http://stackoverflow.com/questions/4780893/use-expect-in-bash-script-to-provide-password-to-ssh-command
  - KDE users can benefit from `ksshaskpass`, which uses KDE's `kwallet` to encrypt the user-password combination

- How do I set my Matlab or Octave version on the cluster?



  - Edit your bash profile `~/.bash_profile` in the SCC (all nodes will see that environment):
    - For Matlab add: `module load matlab/2017b` (example for using Matlab 2017b, adjust it to your preference!)
    - For Octave (current stable version, Octave 4.2.1, requires centos7 nodes) add:

    ```bash
    module use /share/module/centos7
    module load octave/4.2.1
    ```

  - _Note: These tips are for the Boston University cluster but are likely applicable to many Linux clusters._
  - For more help, see the [online BU SCC cluster support](https://www.bu.edu/tech/support/research/system-usage/getting-started/)

- How do I access persistent nodes (i.e. not a login node)?
  - The way to access centos7 nodes manually is by adding the directive `-l centos7=TRUE`, so you can connect to a node like this: `qrsh -l centos7=TRUE`
  - DynaSim manages that for you transparently when submitting loop batches (although it remains to be ported to `array` and `array_one_file`, see issue [#249](https://github.com/DynaSim/DynaSim/issues/249)).