Note: I am not 100% certain this is complete. If it doesn't work ask Julian or Blake

# Installing emacs

`$ brew install --with-cocoa emacs`
`$ ln -s /usr/local/Cellar/emacs/24.4/Emacs.app /Applications`

# Installing cask
`$ brew install cask`

# Installing this configuration

(first, if `~/.emacs.d` exists, you need to move it out of the way, or delete it)

`$ cd ~ && git clone git@github.com:jbtv/.emacs.d`
`$ cd .emacs.d`
`$ cask install`

# Launching emacs:
`$ /usr/local/Cellar/emacs/24.4/Emacs.app/FIXME-JULIAN-FILL-THIS-IN-PLEASE`