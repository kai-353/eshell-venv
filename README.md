# Author

This package has been made by Struan Robertson. This is a fork with some small changes. If you happen to come across this repo, I recommend checking out [the original](https://git.sr.ht/~struanr/eshell-venv) first.

# eshell-venv

An Emacs package providing functions for activating and deactivating Python virtual environments in Eshell.

In Eshell, the commands `activate-venv` and `deactive-venv` can manage virtual environment state.
If no path is passed to `activate-venv` the current working directory is used.

`eshell-venv-mode` automatically enables and disables virtual environments by checking for a virtual environment at each directory change.


## Installation

Currently this package is only available from git.
```
(use-package eshell-venv
  :vc (:url "https://github.com/kai-353/eshell-venv")
  :hook
  (eshell-mode . eshell-venv-mode))
```

Any solution that allows installing packages from git repositories should work, or cloning the git repository and loading it locally.
