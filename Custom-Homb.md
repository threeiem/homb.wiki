# Organization and Basics

## Home Folder for Homb

The default location for homb to install is in your home directory in `~/.homb`. This is also set as `$HOMBASE` in `.bash_profile`. In $HOMBASE there are collections that are organized by folders that **must to contain an `rc` file and a `lib` file**. Optionally homb will also resource `alias` and `completion` files if the folder is included as a collection. 

## Resource File .hombrc

Fresh loads Homb's resource file (see [[Installing Homb]]). This also causes Homb to look for it's own resource file `.hombrc` (in the user's home directory by default). The `.hombrc` file can be used to add additional configurations to your environment or set application specific environments variables. Once fresh loads homb you have access to homb's features and the `.hombrc` file is a great place to start.