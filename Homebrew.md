
## Single user

See the installation and usage guide at https://brew.sh/

<br />

## Multiuser and/or standard (non-admin) user

- **Multiuser**: Your device is shared with other users who also need to use Homebrew. [Homebrew does not officially support multiple installations](https://docs.brew.sh/Installation#multiple-installations-unsupported), and installing it for one user will cause permission issues and Homebrew fails to operate for the other users. 

- **Standard (non-admin)**: If you have a standard user account and it cannot be granted `sudo` priviledges due to e.g. workplace security policy. While most of Homebrew operations can be performed as a standard user, some (including the installation of Homebrew itself) requires the ability to run commands with elevated (`sudo`) privileges.

In case of these scenarios, the following walks through the method of installation and usage [as recommended by Homebrew](https://docs.brew.sh/FAQ#why-does-homebrew-say-sudo-is-bad).

Assumes:

* An administrator account exists on the device. Or if not, you are able to create it yourself or have it created by your IT department.
* You (and the other users) are able to log into the administrator's account.

### Installation

1. Log into your (or the standard user's) account.

1. Open a terminal and log into the administrator's account.

   ```
   su -l ADMIN_USERNAME
   ```

   Note: Replace `ADMIN_USERNAME` with the username for the administrator account.

   You are now working in the administrator's account.

1. Install Homebrew.

   See https://brew.sh/

   ```
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

1. Add Homebrew to the administrator's PATH.

   Open the `.zprofile` file located in the home directory of the administrator account:

   ```
   nano ~/.zprofile
   ```

   Note: If the file doesn't exist already, the above command will still work and `nano` will create the file.

   Add the following and save the file:

   ```
   eval "$(/opt/homebrew/bin/brew shellenv)"
   ```

   Reload the `.zprofile` file:

   ```
   source ~/.zprofile
   ```

1. Verify Homebrew is working.

   ```
   brew help
   ```

   This should print example usage and other useful commands.

1. Log out of the administrator account.

   ```
   logout
   ```

   You are now back in your (or the standard user's) account.

1. Open the `.zprofile` file located in the your (or the standard user's) home directory:

   ```
   nano ~/.zprofile
   ```

   Note: If the file doesn't exist already, the above command will still work and `nano` will create the file.

   Add the following and save the file:

   ```
   eval "$(/opt/homebrew/bin/brew shellenv)"
   ```

   Reload the `.zprofile` file:

   ```
   source ~/.zprofile
   ```

1. Verify Homebrew is working.

   ```
   brew help
   ```

   This should print example usage and other useful commands.

### Usage

Updating Homebrew and installing/upgrading formulas/casks require `sudo` previledges and so you will need to switch to the administrator user to perform them, but otherwise you should be able to use Homebrew as a standard user.

1. Log into your (or the standard user's) account.

1. Open a terminal and log into the administrator's account.

   ```
   su -l ADMIN_USERNAME
   ```

   Note: Replace `ADMIN_USERNAME` with the username for the administrator account.

   You are now working in the administrator's account.

1. Update Homebrew.

   ```
   brew update
   ```

1. Install formula/cask e.g.

   ```
   brew install cask vscodium  --dry-run
   ```

   Note: Remove `--dry-run` to install.

1. Upgrade formula/cask.

   Upgrade all formulas/casks:

   ```
   brew upgrade  --dry-run
   ```

   Or upgrade individual formula/cask e.g.

   ```
   brew upgrade vscodium --dry-run
   ```

   Note: Remove `--dry-run` to upgrade.

1. Log out of the administrator account.

   ```
   logout
   ```

   You are now back in your (or the standard user's) account.

1. Use formula/cask as normal e.g.

   ```
   wget --help
   ```

## Documentation

* [Homebrew Documentation](https://docs.brew.sh/)
* [Command Documentation](https://docs.brew.sh/Manpage)