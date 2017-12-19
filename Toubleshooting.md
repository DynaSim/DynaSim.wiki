## Linux Cluster Troubleshooting
- If you encounter a zlib error when doing a cluster submission, try this:
  ```bash
  module avail zlib # check what zlib versions are available for loading
  module load zlib/1.2.11 # or whatever version is newest from avail call
  ```