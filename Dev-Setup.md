# Development Environment Setup

This project uses [Expo](https://expo.dev/) to handle translation of React's native device features. You can read more about Expo's [environment setup](https://docs.expo.dev/get-started/set-up-your-environment/) and [local app development](https://docs.expo.dev/guides/local-app-development/).

To begin contributing to the app you will need a few tools installed: an Integrated Development Environment (IDE) and a Device Emulator / Simulator.

You will, of course, need to clone the project source code to your local machine and install the dependencies, including Yarn.

## Instructions

### Step 1: Download and install an IDE

[Visual Studio Code (VS Code)](https://code.visualstudio.com/Download) is recommended, however you may use an IDE of your choice. Android Studio and Xcode (see Step 4) both include an IDE.

### Step 2: Clone the repo to your local machine

You may use the git method of your choice, or simply install [GitHub Desktop](https://github.com/apps/desktop).

Using GitHub Desktop (HTTPS):

Choose 'File > Clone Repository > URL' and enter the address below. You will need to select the local folder which will hold the 'sflivingwages-mobile-app' source code folder.
    
    https://github.com/SF-LivingWageCoalition/sflivingwages-mobile-app.git

Using SSH:

    git@github.com:SF-LivingWageCoalition/sflivingwages-mobile-app.git
    
Using [GitHub CLI](https://cli.github.com/):
    
    gh repo clone SF-LivingWageCoalition/sflivingwages-mobile-app

*Note: You cannot commit or push using GitHub CLI, and you can only push to a repo using an HTTPS or SSH URL.*

### Step 3: Install dependencies

Download and install [NodeJS](https://nodejs.org/en/download) (which includes NPM)

Install [Yarn](https://yarnpkg.com/) globally using your system or IDE terminal with the command:

    npm install -g yarn

Open the project directory and install the project dependencies via Yarn with the command:

    yarn

Once yarn finishes installing the packages you may need to restart your IDE.

### Step 4: Download and install an emulator / simulator
[Android Studio](https://developer.android.com/studio) (Windows / Mac / Linux / Chrome)

[Apple Xcode](https://developer.apple.com/xcode/) (Mac only)

Both of these tools provide interfaces for emulating native mobile devices.

### Step 5: (for Android Studio) Setup the device emulator

See the links below for instruction:

- https://docs.expo.dev/workflow/android-studio-emulator/
- https://docs.expo.dev/get-started/set-up-your-environment/?platform=android&device=simulated

### Step 6: Launch Expo

    yarn start

or

    npx expo start

It may take some time for the emulator to load, install the Expo App, and bundle the app before it fully launches.

## Troubleshooting

### Resolving Windows error 'yarn : File C:\Users\\{myUserName}\AppData\Roaming\npm\yarn.ps1 cannot be loaded because running scripts is disabled on this system.'

*You must modify the Powershell execution policy to allow scripts to run. Run Powershell as Administrator and enter the command below:*

    Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned

*For more details see [this post](https://stackoverflow.com/questions/41117421/ps1-cannot-be-loaded-because-running-scripts-is-disabled-on-this-system)*

### Code EACESS on Mac (when installing Yarn, etc)

You may get this error if you do not have Administrator permissions on your machine. Switch to an admin user or give your current user the proper permissions.

Otherwise run the following command to switch to the root user:

    sudo -i

Now try your command again.

### Squiggles everywhere, project doesn't recognize react, types, etc.

This can happen after running the yarn command. Close and restart your IDE.

If this doesn't work, delete the 'node_modules' folder and yarn.lock file, run the yarn command again, and restart the IDE.

### Emulator doesn't launch

If the emulator doesn't launch after starting expo you can try manually launching it, then start expo again. It may take a few moments to spin up the virtual device (especially the first time) so be patient.

### App stuck on loading (spinning circle)

You might have multiple instances of the Expo Go app open within the emulator.

### Cannot reload app

If you cannot reload the app (i.e. changes you make are not reflected) you can manually reload within the device/emualtor or via Terminal. This situation may occur when switching branches.

*Related Error Message: 'No apps connected. Sending "reload" to all React Native apps failed. Make sure your app is running in the simulator or on a phone connected via USB.'*

Manually reload using these methods:

- In-app menu: Open the developer menu in your app (usually by shaking the device or using a keyboard shortcut like Ctrl+M on Android or Ctrl+Cmd+Z on iOS) and select "Reload JS" or "Refresh".

- Terminal: Try running adb reverse tcp:8081 tcp:8081 for Android or ensuring the correct development server URL is set in your app's settings if using a physical device.