# How many times has Ruby Dragon been up?
Really, you wanna know this?  So, it's a pain to do, but the site will allow for it hahaha. You'll have to time travel a bit, but here's how:

```javascript
// DO THIS ONCE!!!
let origDateNow = Date.now;
let startDate = new Date(Date.UTC(2019, 2, 1))
var dateOffset = origDateNow() - startDate;
// First, clear out the existing weather data.
weatherService.__weatherData = [];
// Next, clear out the catchable ranges for ALL fish!
_(Fishes).each(fish => {
  fish.catchableRanges = [];
});
// Before resetting the Date.now() function, we need to insert the
// previous period forecast. The events are still wired up!
prevPeriod = startOfPeriod(dateFns.utc.subHours(eorzeaTime.toEorzea(startDate), 8));
weatherService.insertForecast(prevPeriod, weatherService.calculateForecastTarget(eorzeaTime.toEarth(prevPeriod)));
// Finally, override the Date.now() function. This will immediately force an update to catchable ranges
// and weather forecasts.
Date.now = () => { return origDateNow() - dateOffset };
```
Let the site update first... then continue:
```javascript
// Get The Ruby Dragon's Fish object.
var fish = _(Fishes).findWhere({name: "The Ruby Dragon"});
// STOP TIME NOW!
var frozenTime = origDateNow() - dateOffset;
Date.now = () => { return frozenTime };

// Override the fish watcher's maximum window count.
fishWatcher.maxWindows = 5000;
```

The last part is tricky due to infinite loop prevention.
Keep running this until it stops generating new windows.
```javascript
while (true) {
  fishWatcher.reinitRangesForFish(fish);
  if (eorzeaTime.toEarth(+_(fish.catchableRanges).last().start()) > origDateNow()) {
    // Stop now, we've gone past the present time.
    break;
  }
}

// Filter the catchable ranges to just those before right now.
windows = fish.catchableRanges.filter(function (x) { return eorzeaTime.toEarth(+x.start()) < origDateNow() });
```

And there you have it!

```javascript
// Print each window's start time to the console.
windows.forEach(function (x) { console.log( dateFns.format(eorzeaTime.toEarth(+x.start())) ); })
// Or, compute the total amount of time it's actually been up for.
totalUptime = windows.reduce(function (a, x) {
  return a + Math.ceil(x.asDuration().asMilliseconds() * EORZEA_TO_EARTH);
}, 0);
console.log("Fish has been up for:", moment.duration(totalUptime, 'ms').toString());
```

Taking this further, you can also generate a table of windows that's sortable!
```javascript
windowsTbl = _(windows).map((cr,idx,crs) => {
    let start = eorzeaTime.toEarth(+cr.start());
    let end = eorzeaTime.toEarth(+cr.end());
    let downtime = 0;
    if (idx + 1 < crs.length) {
        downtime = eorzeaTime.toEarth(+crs[idx+1].start()) - end;
    }
    return {
        start: dateFns.format(start),
        duration: moment.duration(Math.ceil(cr.asDuration().asMilliseconds() * EORZEA_TO_EARTH), 'ms').toString(),
        downtime: moment.duration(downtime, 'ms').toString(),
        downtimeValue: downtime,
    };
});
console.table(windowsTbl);
```

# What fish will be up later
**NOTE:** You should just use the `CarbyUtils.timeTravel` command instead. It correctly manages the weather cache.

Maybe you're planning a big fishing get-together, and want to know beginning at a certain time, what the fish windows look like. No problem!

Just like before, we need to alias `Date.now()`, but this time, we don't have to clear the weather cache since we're going into the future.
```javascript
// DO THIS ONCE!!!
let origDateNow = Date.now;
// Pick a date in the future.
let futureDate = new Date(2020, 8, 18, 19);  // 2020-09-18 7pm
// And finally, override Date.now()
Date.now = () => { return +futureDate }
```
Let that execute, and the weather service will take care of forcing a refresh of the fish windows.  Now you can see what'll be up at a specific time.
You'll need to reload the page to restore everything back to normal.