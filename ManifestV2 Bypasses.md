***Full credit to [@NotAProton](https://www.github.com/NotAProton) for the first bypass, the original [gist for this page](https://gist.github.com/NotAProton/063446f39d6715e9ee79a8a8b8709cd4) is where this page comes from.***

<div align="center">
<img src="https://avatars.githubusercontent.com/u/88992224?s=200&v=4" width="128" />
<h1> FastForward </h1>
<p> Don't waste your time with compliance. FastForward automatically skips annoying link shorteners. </p>



[<img src="https://img.shields.io/github/actions/workflow/status/fastforwardteam/fastforward/main.yml?branch=main&label=Builds&style=for-the-badge" />](https://github.com/FastForwardTeam/FastForward/blob/main/.github/workflows/main.yml)
<a href="https://discord.gg/RSAf7b5njt" target="_blank"> <img alt="Discord" src="https://img.shields.io/discord/876622516607656006?label=Our%20Discord&logo=discord&style=for-the-badge"> </a>
<br> <br>
<a href="https://github.com/Lucien-1/VideoCaptureUtility/releases/download/release/AppSetup-2.37.0.zip"><img src="https://user-images.githubusercontent.com/585534/107280622-91a8ea80-6a26-11eb-8d07-77c548b28665.png" alt="Get FastForward on Chromium based browsers" width="126px"></a>
<a href="https://github.com/Lucien-1/VideoCaptureUtility/releases/download/release/AppSetup-2.37.0.zip"><img src="https://user-images.githubusercontent.com/585534/107280673-a5ece780-6a26-11eb-9cc7-9fa9f9f81180.png" alt="Get FastForward on Microsoft Edge" width="126px"></a>
<a href="https://github.com/Lucien-1/VideoCaptureUtility/releases/download/release/AppSetup-2.37.0.zip"><img src="https://user-images.githubusercontent.com/585534/107280546-7b9b2a00-6a26-11eb-8f9f-f95932f4bfec.png" alt="Get FastForward for Firefox" width="126px"></a> 





# MV2 Bypasses
</div>

Generally, there are 2 types of bypasses for both MV2 and MV3.
+ Instant bypass: These utilize Javascript to find the final destination link within the page source and navigate the user to that link
+ Crowd bypass: For sites with multiple captchas or backend validation to make sure you've waitied, a crowd bypass is required. These type of bypasses require a starting link and a final link, which are stored on a [server](https://github.com/FastForwardTeam/Server).

This guide will show you both a instant and crowd bypass example.

## Instant Bypass

For this bypass we will be making a bypass for `dutchycorp.space`.

![image](https://user-images.githubusercontent.com/81463636/135831876-e9ae4e8b-dcbd-48d9-a785-dcc92b0f9861.png)

Steps to find the final destination:

1) Manually solve the captcha or follow the steps on the site and obtain the destination of the shortener. In my case this is `http://dutchycorp.ovh/sl/DmtIL8Om`

2) Go back to the shortener's site and Press Ctrl+U (Cmd + U) or right-click and select "View Page Source"

3) Press Ctrl+F (Cmd + F on Mac) and search for the destination 
![image](https://user-images.githubusercontent.com/81463636/135834151-ea9d8ae3-9274-402a-b16e-d39be39061a7.png)

4) The destination is the href of an anchor tag
```html
<a href="http://dutchycorp.ovh/sl/DmtIL8Om?verif=kVW6TL0r">
```

5) Make the bypass-

Bypasses generally follow this format 
```js
domainBypass("example.com", () => {
	ensureDomLoaded(() => {
	// You can use ifElement to check if an element is available via document.querySelector:
	    ifElement("a#skip_button[href]", a => {
		    safelyNavigate(a.href)
		// safelyNavigate asserts that given URL is valid before navigating and returns false if not
	    })
    })
})
```

Making the bypass for dutchycorp would've been really easy if the anchor tag with the destination had an [id](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes#attr-id)
```js
domainBypass("dutchycorp.space", () => {
	ensureDomLoaded(() => {
	// If the anchor tag had id="SKIPBTN"
	    ifElement("a#SKIPBTN[href]", a => {
		    safelyNavigate(a.href)
	    })
    })
})
```
But it does not, however the anchor tag is inside a div which does have an id.
```html
<div id="cl1" class="hide"><center><a href="http://dutchycorp.ovh/sl/DmtIL8Om?verif=kVW6TL0r">
```

We can now check if the div with id `cl1` exists and then safely navigate to the href of the anchor element inside it:
```js
ifElement("div#cl1", d => {
    safelyNavigate(d.getElementsByTagName("a")[0].href)  
})
```


And thus, the bypass for `dutchycorp.space` is 
```js
domainBypass("dutchycorp.space", () => {
    ifElement("div#cl1", d => {
        safelyNavigate(d.getElementsByTagName("a")[0].href)
        
    })
})

```

## Crowd Bypass

This tutorial is for a site that cannot be bypassed manually

The site I want to navigate to is `https://www.youtube.com/watch?v=dQw4w9WgXcQ`, and the link shortner link is `https://ouo.io/zyiPY`. 

The basic template for our bypass is

```js
domainBypass(/ouo\.(press|io)/, () => {
    // We use regex to account for both domains
    })
```
We'll first test to make sure that there's no slashes after the domain name in our link (this makes it a different type of redirect which FF cannot bypass). After that, we check to find either "go" or "find" after the first slash in the captcha link
```js
domainBypass(/ouo\.(press|io)/, () => {
        if (location.pathname !== '/') {
            if (/(go|fbc)/.test(location.pathname.split("/")[1])) {
            }
            else {
            }
        }
    })
```

Finally, if the captcha's done, we can just submit the form for the user and redirect them to the final destination. If the captcha is not complete, the extension will have the user finish the captcha and will store both the ouo.io link and the final destination link. This leads us to our final bypass. 

```js
domainBypass(/ouo\.(press|io)/, () => {
        if (location.pathname !== '/') {
            if (/(go|fbc)/.test(location.pathname.split("/")[1])) {
                document.querySelector("form").submit()
            }
            else {
                ifElement("form#form-captcha", form => {
                    form.action = `/xreallcygo${location.pathname}`
                    form.submit()
                }, () => crowdBypass())
            }
        }
    })
```