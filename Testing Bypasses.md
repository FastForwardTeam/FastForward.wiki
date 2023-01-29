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

# Testing Bypasses
Nice! You finished writing your first bypass, but now you'll need to test it to make sure it works and can be published to the main repository.

There are multiple ways to find a testing link for your bypass, but generally it's good to try your bypass on at least 3 different links before making a pull request.

***

## Building the Extension
You'll first need to build the extension to load it into your browser.   
Check the [Building the Extension](Building The Extension.md) page to learn how to do that.
Once you do that, you'll need to enable the development extension in your browser.
## Using the Link in a Github Issue

If you are making a bypass for a site mentioned in [an issue](https://github.com/FastForwardTeam/FastForward/issues) and the OP has provided an example link, you can use that link to test your bypass. 

## Making Your Own Link

If you are making a new bypass from scratch or there was no link provided in the issue, you can generate your own link to test your bypass. However, the process of making your own link can vary.

### File-hosting / Link Shortener
These sites tend to be shady, so proceed with caution (and a good [ad-blocker](https://chrome.google.com/webstore/detail/ublock-origin/cjpalhdlnbpafiamejdnhcphjbkeiagm)) on any of these sites. You can choose any website to be the final destination, but I advise against using `google.com` because many websites use Google APIs in their source code, so it may be hard to find how the final destination is loaded. If the site you are testing on requires an account, I HIGHLY recommend using `10minutemail.com` to create a temporary email address.


### Sites With Custom Redirection
These type of sites tend to be easier, as these sites tend to have many outbound links. Simply find an outbound link on the site with your development extension enabled and see whether you are instantly redirected to the final destination.

## Results

If your bypass works, congratulations! You can submit a pull request and have it added to the extension.

If your bypass doesn't work, you should go back and try to find the problem. If you can't find the problem, you can ask for help in the [Discord server](https://discord.gg/8Z3Z9Z9).
