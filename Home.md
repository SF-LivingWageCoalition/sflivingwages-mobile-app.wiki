![San Francisco Living Wage Coalition Logo](images/SFLWC-logo.png)

# Welcome to the SF Living Wage Mobile App Wiki

## About SF Living Wage Coalition

SF Living Wage Coalition is a non-profit organization engaged in transformative thinking of the economy for a more livable, healthy, and prosperous community.

## About the app

In the app, users will be able to share pieces of art (paintings, drawings and digital), photographs and books. Moreover, users will be notified about new events such as art auctions and events that the organization hosts. In the future, users will be able to donate money to the organization, upload events such as rallies or marches, have a wage-rights toolkit, and an interactive real-time map where users can search categories such as legal aid, or find businesses known for wage-theft, unsafe working conditions, and other violations.

The app is dsitributed for both Android and iOS
- [Google Play Store](https://play.google.com/store/apps/details?id=com.sfLiving.sflivingwagecoalition&hl=en)
- [Apple Store](https://apps.apple.com/us/app/id1510663811)

## Tech Stack

| Front End |      |     |
| --------- | ---- | --- |
| TypeScript       | [website](https://www.typescriptlang.org/) | [docs](https://www.typescriptlang.org/docs/) |
| React Native     | [website](https://reactnative.dev/)        | [docs](https://reactnative.dev/docs/getting-started) |
| React Hooks      | [website](https://react.dev/)              | [docs](https://react.dev/reference/react/hooks) |
| React Navigation | [website](https://reactnavigation.org/)    | [docs](https://reactnavigation.org/docs/getting-started) |

| Back End |     |     |
| -------- | --- | --- |
| Node     | [website](https://nodejs.org/en)  | [docs](https://nodejs.org/docs/latest/api/) |
| Express  | [website](https://expressjs.com/) | [docs](https://expressjs.com/en/starter/installing.html) |
| MySQL    | [website](https://www.mysql.com/) | [docs](https://dev.mysql.com/doc/) |
| Knexjs   | [website](https://knexjs.org/)    | [docs](https://knexjs.org/guide/) |

## Views

- Home - Main page of the app
    - Tweets    - Feed of tweets from the SFLivingWage X.com account (https://x.com/SFLivingWage)
    - News      - Feed of articles (replicated from website)
    - Events    - Events calendar (replicated from website) (https://www.livingwage-sf.org/events-mobile-calendar/)
    - Media     - Feed of videos from the SFLivingWage YouTube channel (https://www.youtube.com/@sflivingwage)

- Campaigns - Articles on various campaigns by SFLivingWage (replicated from website)

- Auction - Items available to purchase or bid on (replicated from website)

- Assist - Form to submit for assistance on rights issues

## Development Environment Setup

This project uses [Expo](https://expo.dev/) to handle translation of React's native device features. You can read more about Expo's [environment setup](https://docs.expo.dev/get-started/set-up-your-environment/) and [local app development](https://docs.expo.dev/guides/local-app-development/).

To begin contributing to the app you will need a few tools installed: an Integrated Development Environment (IDE) and a Device Emulator / Simulator.

You will, of course, need to clone the project source code to your local machine and install the dependencies, including Yarn.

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

Download and install [NodeJS and NPM](https://nodejs.org/en/download)

Using your system or IDE terminal, open the project directory and install the dependencies via [NPM](https://www.npmjs.com/):

    npm install

Install [Yarn](https://yarnpkg.com/)

    npm install -g yarn

*Note: Resolving Windows error 'yarn : File C:\Users\\{myUserName}\AppData\Roaming\npm\yarn.ps1 cannot be loaded because running scripts is disabled on this system.'*

*You must modify the Powershell execution policy to allow scripts to run. Run Powershell as Administrator and enter the command below:*

    Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned

*For more details see [this post](https://stackoverflow.com/questions/41117421/ps1-cannot-be-loaded-because-running-scripts-is-disabled-on-this-system)*

### Step 4: Download and install an emulator / simulator
[Android Studio](https://developer.android.com/studio) (Windows / Mac / Linux / Chrome)

[Apple Xcode](https://developer.apple.com/xcode/) (Mac only)

Both of these tools provide interfaces for emulating native mobile devices.

### Step 5: (for Android Studio) Setup the device emulator

See the links below for instruction:

- https://docs.expo.dev/workflow/android-studio-emulator/
- https://docs.expo.dev/get-started/set-up-your-environment/?platform=android&device=simulated

### Step 6: Launch Expo

    npx expo start

### Troubleshooting

If the emulator doesn't launch after starting expo you can try manually launching it, then start expo again. It may take a few moments to spin up the virtual device (especially the first time) so be patient.