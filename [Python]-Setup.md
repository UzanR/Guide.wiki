# Install numpy, reportlab
### Install homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
`brew --version`

### Install 'pyenv' using HomeBrew
`brew install pyenv`

### Add pyenv initialization to your shell profile (e.g., ~/.bashrc, ~/.zshrc, or ~/.bash_profile):
`if which pyenv > /dev/null; then eval "$(pyenv init -)"; fi`

### Restart your shell or run source ~/.your_shell_profile to apply the changes.
`source ~/.your_shell_profile`

### List available Python versions
`pyenv install --list`

### Install a specific Python version
`pyenv install 3.x.x`

### Set the global or local Python version:
`pyenv global 3.x.x  # Set the global Python version
pyenv local 3.x.x   # Set the Python version for a specific directory
`

### install numpy
`pip3 install numpy`

### install reportlab
`pip3 install reportlab`