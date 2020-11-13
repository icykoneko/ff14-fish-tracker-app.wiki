Often, I am asked to support niche features that maybe don't make sense for everyone, or are kinda UI odd.  Luckily, there's a lot of API exposed for those willing to hit F12.

# Generating a list of bait needed to catch remaining fish:
```javascript
_(ViewModel.fishEntries).chain()
  .reject((fish) => fish.isCaught)
  .map((fish) => fish.bait[0])
  .filter(x => x)
  .map(x => x.name)
  .unique()
  .sort()
  .value()
```