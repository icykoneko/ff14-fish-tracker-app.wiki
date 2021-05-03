Are you new to the Fish Tracker?  It's definitely a pain to try and find all the fish on the list, especially since it's constantly updating.  Luckily, if you've been tracking your progress with Teamcraft, you can transfer you progress to this site!

# Importing from Teamcraft

**NOTE:** This method **will replace** any progress you've saved on the Carby Fish Tracker. It will not modify your other settings for the site though. It's very important you follow the directions exactly.

* Log in to your Teamcraft profile.
* Press `F12` to open the browser console.
* Run the following command, and copy the result to notepad as plaintext:
```javascript
console.log("[" + JSON.parse(localStorage['auth:user']).gatheringLogProgression + "]")
```

At this point, you should have a text block similar to this:
```text
[4869,4870,4776,4871,4872,4874,4876,4885,7707,7685,4873,4883,7678,5460,20216,20237,27417,27411,27415,27410,27418]
```

* Open the Carby Fish Tracker site
* Click on the gears in the upper right menu, then **Import Settings**.
* In the text box, paste the text you copied from Teamcraft.
* Click **Load** and now the tracker will have replaced your progress with that of Teamcraft.