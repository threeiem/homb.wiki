# Library Functions

These are functions contained in the homb lib file `$HOMBASE/bash/lib`

## test_symlink

**`test_symlink FILENAME [TARGET]`**

Checks for the symbolic link `FILENAME` to see if it is valid or not. If the link is valid then it returns true. If the link is broken or cyclical it returns false. 

Passing a `TARGET` path string tell `test_symlink` to test if the link is a working link and if it links to the `TARGET` path. Only if the link is working **and** the link points to the `TARGET` will `test_symlink` return true.