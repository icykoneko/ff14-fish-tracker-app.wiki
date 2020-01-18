Eventually, I will fix the issue itself, but in the meantime, if you are getting errors trying to import your settings from the HTTP version to the HTTPS version, try the following:

* Hit **F12** to open the DevTools window.
* From the console, run `console.log(encodeURI(localStorage.fishTrackerSettings))`
* Copy that massive string to your clipboard
* Switch to the HTTPS version
* Hit **F12** again to open the DevTools window for the HTTPS site.
* Paste the string into the following code snippet where I've labeled *PASTE_HERE*.  **DO NOT REMOVE THE QUOTES**:
```javascript
localStorage.fishTrackerSettings=decodeURI("PASTE_HERE")
```
* Refresh the page, and the settings should take hold.

Please note, this method only works for devices with a DevTool console (something that allows you to execute arbitrary JavaScript on the current page.)  It may not work for mobile devices.