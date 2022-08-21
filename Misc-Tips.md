Often, I am asked to support niche features that maybe don't make sense for everyone, or are kinda UI odd.  Luckily, there's a lot of API exposed for those willing to hit F12.

# Generating a list of bait needed to catch remaining fish:
```javascript
_(ViewModel.fishEntries).chain()
  .reject((fish) => fish.isCaught)
  .reduce((memo, fish) => _.union(memo, [fish], fish.intuitionEntries), [])
  .map((fish) => fish.bait[0])
  .filter(x => x)
  .map(x => x.name)
  .unique()
  .sort()
  .value()
```

# Generating a list of bait needed to catch pinned fish:
This variation might be useful if planning a fishing trip, combined with the time travel command.  It's the same as above, but we change the first step to a filter on isPinned:
```javascript
_(ViewModel.fishEntries).chain()
  .filter((fish) => fish.isPinned)
  .reduce((memo, fish) => _.union(memo, [fish], fish.intuitionEntries), [])
  .map((fish) => fish.bait[0])
  .filter(x => x)
  .map(x => x.name)
  .unique()
  .sort()
  .value()
```
