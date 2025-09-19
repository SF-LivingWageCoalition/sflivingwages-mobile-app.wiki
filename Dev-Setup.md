# Development Environment Setup

This project uses [Expo](https://expo.dev/) to handle translation of React's native device features. You can read more about Expo's [environment setup](https://docs.expo.dev/get-started/set-up-your-environment/) and [local app development](https://docs.expo.dev/guides/local-app-development/).

## What You'll Need

To begin contributing to the app you will need to install several tools:

- **Git** - for version control and cloning the repository
- **An IDE** - for editing code (we recommend Visual Studio Code)
- **Node.js and Yarn** - for managing dependencies
- **A device emulator/simulator** - for testing the app

_Expected setup time: 30-60 minutes depending on your internet connection and system_

## Instructions

### Step 1: Install Git

Git is required to clone the repository and manage version control.

**Check if Git is already installed:**

```bash
git --version
```

If you don't have Git installed, it's the first thing you need. It's the standard tool for managing version control and interacting with this repository.

**Recommendation:** Download and install Git from the official website, [git-scm.com](https://git-scm.com/downloads).

#### Install on Windows
1.  Visit the [Git Downloads page](https://git-scm.com/downloads). The correct installer for Windows should be automatically suggested.
2.  Run the downloaded `.exe` file.
3.  For most users, simply clicking "Next" through the installer screens to accept the default settings is sufficient.
4.  To verify the installation, open your command prompt or Git Bash and run:
    ```sh
    git --version
    ```

#### Install on macOS
1.  Open your terminal and check if Git is already installed by running `git --version`.
2.  If Git is not installed, macOS will often prompt you to install the Xcode Command Line Tools, which includes Git.
3.  Alternatively, if you use [Homebrew](https://brew.sh), you can install or update Git with:
    ```sh
    brew install git
    ```

#### Install on Linux (Ubuntu/Debian)
1.  Update your package list and install Git using `apt`:
    ```sh
    sudo apt-get update
    sudo apt-get install git
    ```

_Note: After installing Git, you may need to restart your terminal or IDE._

### Step 2: Download and install an IDE

[Visual Studio Code (VS Code)](https://code.visualstudio.com/Download) is recommended, however you may use an IDE of your choice. Android Studio and Xcode (see Step 5) both include an IDE.

### Step 3: Clone the repo to your local machine

Open up a terminal and cd to the directory where you would like to save the repo, then type the universal Git command:
```
git clone https://github.com/SF-LivingWageCoalition/sflivingwages-mobile-app.git
```

Or one of the following methods:
Using [GitHub CLI](https://cli.github.com/):
```
gh repo clone SF-LivingWageCoalition/sflivingwages-mobile-app
```

Using SSH:

```
git@github.com:SF-LivingWageCoalition/sflivingwages-mobile-app.git
```

Using GitHub Desktop (HTTPS):
Installation: [GitHub Desktop](https://github.com/apps/desktop).

Choose 'File > Clone Repository > URL' and enter the address below. You will need to select the local folder which will hold the 'sflivingwages-mobile-app' source code folder.

```
https://github.com/SF-LivingWageCoalition/sflivingwages-mobile-app.git
```

_Note: You cannot commit or push using GitHub CLI, and you can only push to a repo using an HTTPS or SSH URL._

### Step 4: Install dependencies

**Install Node.js:** Download and install [NodeJS](https://nodejs.org/en/download) (which includes NPM)

**Install Yarn globally:** Using your system or IDE terminal, run:

```bash
npm install -g yarn
```

_Note: After installing global packages, restart your terminal or IDE._

**Install project dependencies:** Open the project directory in your terminal and install the project dependencies via Yarn:

```bash
yarn
```

Once yarn finishes installing the packages you may need to restart your IDE.

### Step 5: Download and install an emulator / simulator

Choose one or both options below:

**Android Studio** (Windows / Mac / Linux / Chrome OS)

- Download from [Android Studio](https://developer.android.com/studio)
- Follow setup instructions at:
    - https://docs.expo.dev/workflow/android-studio-emulator/
    - https://docs.expo.dev/get-started/set-up-your-environment/?platform=android&device=simulated
- Once you have it installed, open the app. On the homescreen window, click on the 3 vertical dots in the upper right (More Actions) and select Virtual Device Manager. Select your virtual device (or create a new one) and press the play button. This will start your virtual Android phone.

**Apple Xcode** (Mac only)

- Download from [Apple Xcode](https://developer.apple.com/xcode/)
- Follow setup instructions in Expo's documentation
- Once you have it installed, open the app and go to the Xcode menu, then select Open Developer Tool, then select Simulator, which will open up the Simulator app.

Both of these tools provide interfaces for emulating native mobile devices.

### Step 6: Launch Expo

Start the development server with:

```bash
yarn start
```
If the start is successful, you will see a menu of options. Select "a" to open up the Android simulator (simulator must already be running in the Android Studio app) or "i" for the iOS simulator (simulator must already be running in Xcode Simulator app).

_Note: It may take some time for the emulator to load, install the Expo Go app, and bundle the app before it fully launches._

## Git Workflow for Contributors

Once you have the development environment set up and running, you'll need to understand the basic Git workflow to contribute changes to the project.

### Basic Git Command Flow

Follow this sequence when making changes to the codebase:

#### 1. Check current status

```bash
git status
```

This shows which files have been modified, added, or deleted.

#### 2. Stage your changes

```bash
git add file1 folder1/ file2 # whatever files or directories you want to add
# or to add all changes:
git add .
```

#### 3. Verify staging (optional but recommended)

```bash
git status
```

Double-check that the correct files are staged (shown in green).

#### 4. Commit your changes

```bash
git commit
```

This opens a text editor (usually Vim) for your commit message.

#### 5. Writing commit messages in Vim

When the editor opens:

- Press `i` to enter insert mode
- Type your commit message (keep it concise and descriptive)
- Press `Esc` to exit insert mode
- Type `:wq` and press Enter to save and quit

#### 6. Push to the repository

```bash
# the first time you commit to a branch, type:
git push -u origin branchname # replace "branchname" with your current branch
# for every time after that, simply type:
git push
```

### Example Workflow

```bash
# Check what's changed
git status

# Add specific files or all changes
git add src/components/NewComponent.tsx
# or: git add .

# Verify staging
git status

# Commit with message
git commit
# (Vim opens - press 'i', type message, Esc, ':wq')

# Push changes
git push
```

### Quick Vim Reference

- `i` - Enter insert mode (start typing)
- `Esc` - Exit insert mode
- `:wq` - Save and quit
- `:q!` - Quit without saving (if you need to cancel)

_Tip: You can also use `git commit -m "Your commit message"` to skip the Vim editor entirely._

## Troubleshooting

### Resolving Windows error 'yarn : File C:\Users\{myUserName}\AppData\Roaming\npm\yarn.ps1 cannot be loaded because running scripts is disabled on this system.'

_You must modify the Powershell execution policy to allow scripts to run. Run Powershell as Administrator and enter the command below:_

```
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

_For more details see [this post](https://stackoverflow.com/questions/41117421/ps1-cannot-be-loaded-because-running-scripts-is-disabled-on-this-system)_

### Code EACESS on Mac (when installing Yarn, etc)

You may get this error if you do not have Administrator permissions on your machine. Switch to an admin user or give your current user the proper permissions.

Otherwise run the following command to switch to the root user:

```
sudo -i
```

Now try your command again.

### Git Authentication Issues

If you encounter authentication errors when cloning or pushing:

- For HTTPS: You may need to set up a Personal Access Token (GitHub no longer accepts passwords)
- For SSH: You'll need to set up SSH keys in your GitHub account
- See GitHub's documentation on [authentication](https://docs.github.com/en/authentication)

### Squiggles everywhere, project doesn't recognize react, types, etc.

This can happen after running the yarn command. Close and restart your IDE.

If this doesn't work, delete the 'node_modules' folder and yarn.lock file, run the yarn command again, and restart the IDE.

### Emulator doesn't launch

If the emulator doesn't launch after starting expo you can try manually launching it, then start expo again. It may take a few moments to spin up the virtual device (especially the first time) so be patient.

### App stuck on loading (spinning circle)

You might have multiple instances of the Expo Go app open within the emulator.

### Cannot reload app

If you cannot reload the app (i.e. changes you make are not reflected) you can manually reload within the device/emulator or via Terminal. This situation may occur when switching branches.

_Related Error Message: 'No apps connected. Sending "reload" to all React Native apps failed. Make sure your app is running in the simulator or on a phone connected via USB.'_

Manually reload using these methods:

- In-app menu: Open the developer menu in your app (usually by shaking the device or using a keyboard shortcut like Ctrl+M on Android or Ctrl+Cmd+Z on iOS) and select "Reload JS" or "Refresh".
    
- Terminal: Try running adb reverse tcp:8081 tcp:8081 for Android or ensuring the correct development server URL is set in your app's settings if using a physical device.