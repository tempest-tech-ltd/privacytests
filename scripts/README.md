# PrivacyTests.org tests

This directory includes scripts to run browser privacy tests (fingerprinting resistance, partitioning between websites, etc.), save the results to a JSON file, and render those results in web pages.

## Set up

PrivacyTests can run tests on browser on Mac, iOS and Android. Depending on the platform, you will need to install a few things. (Windows is not currently supported.)

### On Mac

```
brew install mkcert
mkcert -install
```

You may need to set Settings > Privacy & Security > Full Disk Access > Terminal > (enabled)

### On Linux

Only Chromium-based browsers work. Install `certutil` and `openssl`:

```
sudo apt install libnss3-tools openssl
```

Set `CI=1` for each run: the preview image of the results needs Chrome on a Mac. The `dns` category needs macOS.

### iOS

You will need to use a Mac to run iOS tests. On the command line, enter:

```
brew install ideviceinstaller
```

### Android

```
brew cask install android-platform-tools
```

### Finally

On all platforms:

`npm install`

You're ready to go!

## Usage

Run tests with command-line flags. `--browser` is required:

`node test --browser=firefox --out=../firefox.json`

Options:

* `--browser=firefox`: the browser to test (chrome, firefox, brave, opera, edge, vivaldi, etc.)
* `--android`: run on Android
* `--ios`: run on iOS
* `--incognito`: run tests in private browsing windows
* `--tor`: run in Tor windows (Brave)
* `--nightly`: use nightly browser builds where applicable
* `--aggregate`: combine results in the rendered output (enabled by default)
* `--debug`: don't close the browser after the test is done
* `--app-dir=/path/to/apps`: directory containing browsers (default: `/Applications/`)
* `--filename=my-results`: filename prefix for results files
* `--out=./results.json`: full path for the results JSON file
* `--categories=misc,https`: limit test categories (`main`, `misc`, `https`, `session`, `trackingCookies`, `dns`, `deviceFingerprint`, `settingsFingerprint`)
* `--skip=dns`: skip test categories
* `--hurry`: skip the 60s feature-flag warmup on desktop
* `--kill`: quit all desktop browsers
* `--versions`: print installed browser versions

For example:

`node test --browser=firefox --filename=temp`

writes results to `temp*`

### Extra browsers

To test a browser that the scripts do not list, describe it in a JSON file and set `EXTRA_BROWSERS` to the path of that file. Use absolute paths:

```json
{
  "mybrowser": {
    "name": "My Browser",
    "command": "/opt/mybrowser/mybrowser",
    "privateFlag": "incognito",
    "basedOn": "chromium",
    "icon": "/path/to/mybrowser.png"
  }
}
```

`node test --browser=mybrowser --categories=misc` then runs it. The fields are those of the browser lists in `desktop-constants.js` (macOS) and `desktop-linux.js`. macOS finds the app by its `name`, Linux runs `command`. `icon` is optional.

## Publishing the website

The live site is the sibling repo [privacytests-website](https://github.com/privacytests/privacytests-website). Clone it next to `privacytests.org` (or set `WEBSITE_DIR`). Then:

1. `node prepare <YYYYMMDD>` — copies rendered results into the website repo and `git add`s them
2. Commit and push in `privacytests-website` (and any related copy changes here, e.g. `assets/copy/news.md`)
3. `node bump` — bumps the local issue number

Running tests does not require the website checkout.

## Development

To hack on the code, and get fast feedback, use:

`npm run develop`

When you run browser tests, when they complete the /results.html page will be updated. If you save a change to render.js, the page will also be updated.

