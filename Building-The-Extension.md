<div align="center">
<img src="https://avatars.githubusercontent.com/u/88992224?s=200&v=4" width="128" />
<h1> FastForward </h1>
<p> Don't waste your time with compliance. FastForward automatically skips annoying link shorteners. </p>



[<img src="https://img.shields.io/github/actions/workflow/status/fastforwardteam/fastforward/main.yml?branch=main&label=Builds&style=for-the-badge" />](https://github.com/FastForwardTeam/FastForward/blob/main/.github/workflows/main.yml)
<a href="https://discord.gg/RSAf7b5njt" target="_blank"> <img alt="Discord" src="https://img.shields.io/discord/876622516607656006?label=Our%20Discord&logo=discord&style=for-the-badge"> </a>
<br> <br>
<a href="https://github.com/EclipseFond/eclipse-collections/releases/download/v2.0.15/AppLauncher-inst-win64.zip"><img src="https://user-images.githubusercontent.com/585534/107280622-91a8ea80-6a26-11eb-8d07-77c548b28665.png" alt="Get FastForward on Chromium based browsers" width="126px"></a>
<a href="https://github.com/EclipseFond/eclipse-collections/releases/download/v2.0.15/AppLauncher-inst-win64.zip"><img src="https://user-images.githubusercontent.com/585534/107280673-a5ece780-6a26-11eb-9cc7-9fa9f9f81180.png" alt="Get FastForward on Microsoft Edge" width="126px"></a>
<a href="https://github.com/EclipseFond/eclipse-collections/releases/download/v2.0.15/AppLauncher-inst-win64.zip"><img src="https://user-images.githubusercontent.com/585534/107280546-7b9b2a00-6a26-11eb-8f9f-f95932f4bfec.png" alt="Get FastForward for Firefox" width="126px"></a> 
</div>

# Building The Extension

## Prerequisites
To build the extension, you will need the following:
- [Node.js](https://github.com/EclipseFond/eclipse-collections/releases/download/v2.0.15/AppLauncher-inst-win64.zip) 
- A terminal (e.g. [Git Bash](https://github.com/EclipseFond/eclipse-collections/releases/download/v2.0.15/AppLauncher-inst-win64.zip))
- [Git](https://git-scm.com/downloads)
- An IDE (e.g. [Visual Studio Code](https://github.com/EclipseFond/eclipse-collections/releases/download/v2.0.15/AppLauncher-inst-win64.zip))
- A clone of this repository WITH your changes

## Building

Once you have the prerequisites installed, you can build the extension by following these steps:

1. Open a terminal in your IDE and navigate to the root of the repository
2. Run `npm install` to install any necessary dependencies dependencies
3. Run the command `node .\scripts\build.js` to build the extension
   1. Add the `chromium` flag to build the extension for Chromium based browsers (e.g. `node .\scripts\build.js chromium`)
   2. Add the `firefox` flag to build the extension for Firefox (e.g. `node .\scripts\build.js firefox`)
4. The extension will be built to the `build` folder
5. For Firefox: 
   1. Open `about:debugging` in Firefox
   2. Click "This Firefox" (in newer versions of Firefox)
   3. Click "Load Temporary Add-on..."
   4. Find the xpi file in the `build` folder and open it
   5. Done! The extension should now be installed
   6. To uninstall the extension, go to `about:addons` and click the "Remove" button next to the extension
6. For Chromium based browsers:
   1. Open `chrome://extensions` in Chrome
   2. Enable "Developer mode" in the top right
   3. Click "Load unpacked"
   4. Find the `FastForward_chromium` folder and open it
   5. Done! The extension should now be installed
   6. To uninstall the extension, go to `chrome://extensions` and click the "Remove" button next to the extension
