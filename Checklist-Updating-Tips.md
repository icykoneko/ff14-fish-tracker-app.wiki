Are you new to the Fish Tracker?  It's definitely a pain to try and find all the fish on the list, especially since it's constantly updating.  Luckily, if you've been tracking your progress with Teamcraft, you can transfer you progress to this site!

# Importing from Teamcraft

* Log in to your Teamcraft profile.
* Press `F12` to open the browser console.
* Run the following command, and copy the result:
```javascript
console.log("ids = [" + JSON.parse(localStorage['auth:user']).gatheringLogProgression + "]")
```

* Open the Carby Fish Tracker site
* Press `F12` to open the browser console.
* Paste the text you copied from Teamcraft's browser console.
* Run the remaining commands below:
```javascript
justFish = Fishes.map(fish => fish.id);
completedFish = _(ids).filter((v) => {return _.contains(justFish, v)});
ViewModel.settings.completed = completedFish;
ViewModel.saveSettings();
```

* Reload the tracker, and the checklist will now be up-to-date.