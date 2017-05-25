# Install fresh

The Homb project only works with Fresh. Install [fresh](http://freshshell.com/ "...so so fresh.") with the following:

```
bash -c "`curl -sL get.freshshell.com`"
```

# Configure Bash (~/.bash_profile)

Once  <a href="http://freshshell.com/">fresh</a> is downloaded add this to your
~/.bash_profile file (**not ~/.bashrc**).

```
export HOMBASE="${HOME}/.homb"
export FASHO="${HOME}/.fresh/build/shell.sh" && test -f $FASHO && source $FASHO
```
# Configure (~/.freshrc)

Add this to the .freshrc file. In this example we are using "~/.homb/" as the 
setting for the $HOMBASE environment variable in the .bash_profile file.

```
# fresh make me a homb
fresh threeiem/homb . --file=~/.homb/

# fresh load homb
fresh threeiem/homb rc
```

