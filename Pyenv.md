## Installation

### Mac

1. Install **pyenv** with Homebrew. If installing in a multiuser environment or for a standard (non-admin) user, see the [usage guide](https://github.com/kunika/braindump/wiki/Homebrew#usage).

   ```
   brew install pyenv
   ```

1. Add the following to `~/.zprofile` to load **pyenv** automatically.

   ```
   eval "$(pyenv init -)"
   ```

Optionally, if you want to manage your virtual environment using **virtualenv** instead of **venv**, install **pyenv-virtualenv** as well:

   1. Install **pyenv-virtualenv** with Homebrew. If installing in a multiuser environment or for a standard (non-admin) user, see the [usage guide](https://github.com/kunika/braindump/wiki/Homebrew#usage).

      ```
      brew install pyenv-virtualenv
      ```

   1. Add the following to `~/.zprofile` to load **pyenv-virtualenv** automatically.

      ```
      eval "$(pyenv virtualenv-init -)"
      ```

<br />

## Usage

- List all Python versions installed

   ```
   pyenv versions
   ```

   The output will look like this:

   ```
   * system (set by /Users/kunika/.pyenv/version)
     3.12.0
     3.11.2
   ```

   The astrisk (*) indicates the version that is currently active e.g. the system Python version in the above example output.

- List all Python versions available to install

   ```
   pyenv install --list
   ```

   `grep` can be used to filter the list e.g. to see all the available versions 3.10 through 3.12:
   
   ```
   pyenv install --list | grep " 3\.1[0-2]"
   ```

- Install a Python version

   ```
   pyenv install PYTHON_VERSION
   ```
   
   For example, to install the version 3.11.2:

   ```
   pyenv install 3.11.2
   ```

   Add the `-v` flag to execute the command in verbose mode:

   ```
   pyenv install -v PYTHON_VERSION
   ```

   Each version installed is located in the **pyenv** root directory e.g. **~/.pyenv/versions/**.

- Remove a Python version

   ```
   pyenv uninstall PYTHON_VERSION
   ```

   For example, to uninstall the version 3.11.2:

   ```
   pyenv uninstall 3.11.2
   ```

- Set a project- or application-specific Python version

   ```
   pyenv local PYTHON_VERSION
   ```

   For example, to set the local version to 3.11.2:

   ```
   pyenv local 3.11.2
   ```

- Set the system-wide default Python version

   ```
   pyenv global PYTHON_VERSION
   ```

   For example, to set the global version to 3.11.2:

   ```
   pyenv global 3.11.2
   ```

## Create a virtual environment
   
### Using venv

**In your project directory:**

1. Set the project Python version.

   ```
   pyenv local PYTHON_VERSION
   ```

   For example, to set the project Python version to 3.11.2:

   ```
   pyenv local 3.11.2
   ```

1. Create a virtual environment with **venv**.

   ```
   python3 -m venv ENVRIONMENT_NAME
   ```

   For example, to create a virtual environment named 'myproject':

   ```
   python3 -m venv myproject
   ```

1. Activate the virtual environment.

   ```
   source PATH/TO/ENVIRONMENT_NAME/bin/activate
   ```

   For example, for a virtual environment named 'myproject':

   ```
   source myproject/bin/activate
   ```

1. Verify Python version.

   ```
   python -V
   ```

   The version output should match the version you set for your virtual environment e.g.

   ```
   Python 3.11.2
   ```
   

### Using pyenv-virtualenv

You will need to have the **pyenv-virtualenv** package installed, see the installation instructions above.

**In your project directory:**

1. Create a virtual environment.

   ```
   pyenv virtualenv PYTHON_VERSION ENVIRONMENT_NAME
   ```

   For example, to create a virtual environment named 'myproject' with Python version 3.11.2:

   ```
   pyenv virtualenv 3.11.2 myproject
   ```

1. Activate the virtual environment.

   ```
   pyenv local ENVIRONMENT_NAME
   ```

1. Verify Python version.

   ```
   python -V
   ```

   The version output should match the version you created your virtual environment with e.g.

   ```
   Python 3.11.2
   ```

