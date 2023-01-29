<div align="center">
<img src="https://avatars.githubusercontent.com/u/88992224?s=200&v=4" width="128" />
<h1> FastForward </h1>
<p> Don't waste your time with compliance. FastForward automatically skips annoying link shorteners. </p>



[<img src="https://img.shields.io/github/actions/workflow/status/fastforwardteam/fastforward/main.yml?branch=main&label=Builds&style=for-the-badge" />](https://github.com/FastForwardTeam/FastForward/blob/main/.github/workflows/main.yml)
<a href="https://discord.gg/RSAf7b5njt" target="_blank"> <img alt="Discord" src="https://img.shields.io/discord/876622516607656006?label=Our%20Discord&logo=discord&style=for-the-badge"> </a>
<br> <br>
<a href="https://github.com/FastForwardTeam/FastForward#why-is-fastforward-no-longer-on-the-chrome-web-store"><img src="https://user-images.githubusercontent.com/585534/107280622-91a8ea80-6a26-11eb-8d07-77c548b28665.png" alt="Get FastForward on Chromium based browsers" width="126px"></a>
<a href="https://microsoftedge.microsoft.com/addons/detail/fastforward/ldcclmkclhomnpcnccgbgleikchbnecl"><img src="https://user-images.githubusercontent.com/585534/107280673-a5ece780-6a26-11eb-9cc7-9fa9f9f81180.png" alt="Get FastForward on Microsoft Edge" width="126px"></a>
<a href="https://addons.mozilla.org/firefox/addon/fastforwardteam/"><img src="https://user-images.githubusercontent.com/585534/107280546-7b9b2a00-6a26-11eb-8f9f-f95932f4bfec.png" alt="Get FastForward for Firefox" width="126px"></a> 
</div>


# How To Write Bypasses
This section will show you how to write bypasses for FastForward, which you can then submit in a Pull Request!


***

## Prerequisites

While the Custom Bypass section in the extension settings is perfectly fine for making a lone bypass, making many bypasses will require you to have these skills and tools:

+ Basic knowledge of JavaScript and HTML
+ IDE/Code Editor
  + [Visual Studio Code](https://code.visualstudio.com) is an excellent free IDE for web development
  + [Webstorm](https://www.jetbrains.com/webstorm) is a paid IDE for web development that has many excellent features (free for students)
+ Internet browser which allows sideloading extensions
    + [Google Chrome](https://www.google.com/chrome) and [Firefox Developer Edition](https://www.mozilla.org/en-US/firefox/developer) are preferred because these are based on the 2 types of browsers that we create the extension for
+ Knowledge about Git and Github (PRs, squash and rebase commits, Github Actions, etc.)
+ Knowledge about different coding styles used in web development
+ [Node.Js](https://nodejs.org/en/download/) 
+ [Git](https://git-scm.com/downloads) (MUST HAVE)
+ [Github Desktop](https://desktop.github.com) (OPTIONAL but nice if you are not accustomed to Git on the command line)
+ A personal fork of this repository
+ OPTIONAL but useful: A virtual machine to test new bypasses (any development versions of FastForward will not affect your main extension) and to protect your PC against any unsavory sites
  + [VMWare Workstation Player](https://www.vmware.com/products/workstation-player.html) is a free virtual machine software that works well for testing
  + Windows Sandbox on Pro versions of Windows 10/11 works well for a clean slate every time

## Rules to Follow
+ Make sure to follow the code style set in [CODE_STYLE.md](https://github.com/FastForwardTeam/FastForward/blob/main/docs/CODE_STYLE.md#code-style)
+ DO NOT make bypasses for NSFW sites, this could remove our extension from web stores; we will not merge bypasses for NSFW sites
+ Before making a bypass, make sure that you aren't creating a bypass that's already there (Ctrl + F)
  + For mv2 bypasses, check the [injection-script.js](https://github.com/FastForwardTeam/FastForward/blob/main/src/js/injection_script.js) file
  + For mv3 bypasses, check the [bypasses](https://github.com/FastForwardTeam/FastForward/tree/manifest-v3/src/bypasses) folder
