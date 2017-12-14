Two files with same name in different directories:
- `dsLocateModelFiles()` searches the current working directory and then your Matlab/Octave path.
- The file in the current working directory (if one exists) is prioritized first
- Then files in directories earlier in the Matlab/Octave path will be prioritized over files in directories appearing later.

X.mech vs X.txt:
- '.mech' should always be used; it is prioritized over '.txt'.