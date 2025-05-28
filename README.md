# eshell-venv

An Emacs package providing functions for activating and deactivating Python virtual environments in Eshell.

In Eshell, the commands `activate-venv` and `deactive-venv` can manage virtual environment state.
If no path is passed to `activate-venv` the current working directory is used.

`eshell-venv-mode` automatically enables and disables virtual environments by checking for a virtual environment at each directory change.


## Installation 

Currently this package is only available from git.

My setup using the [Elpaca](https://github.com/progfolio/elpaca) package manager looks like this:
``` emacs-lisp
(use-package eshell-venv
  :ensure
  (:repo "https://git.sr.ht/~struanr/eshell-venv")
  :hook
  (eshell-mode . eshell-venv-mode))
```

Any solution that allows installing packages from git repositories should work, or cloning the git repository and loading it locally.

## Contributing 

Please send any patches, issues, or questions to my [mailing list](https://lists.sr.ht/~struanr/emacs-package-development).
