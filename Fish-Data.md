# Fish Data Specification
All of the fish data is stored in a YAML-backed "database" (`private/fishData.yaml`) so-to-speak.

## Fish Data Entry
See the `private/fishDataTemplate.yaml` file for a copy-paste starter template. Here's how it gets filled out:
```yaml
# All text names are from the English DAT files. The processor will not understand anything else, sorry...

# The name of the fish: `Item/Name`
- name:
# For normal fishing, this is the fishing hole: `FishingSpot/PlaceName/Name`
# For spearfishing nodes, it gets tricky.
#   Always visible spearfishing nodes use: `GatheringPoint/PlaceName/Name`
#   Special nodes use the `GatheringPoint/GatheringPointBase` integer value.
  location:
# The startHour and endHour define the fish's catchable window. Use 24-hour notation
  startHour: 0
  endHour: 24
# If the fish depends upon a weather transition, `previousWeatherSet` is an array
# of weather conditions that must precede `weatherSet`.
  previousWeatherSet:
  - Clouds
# An array of weather the fish is catchable during: `Weather/Name`
  weatherSet:
  - Gusts
# An array consisting of the initial bait, followed by any mooched fish. Use `Item/Name`
# At this time, it's not possible to specify multiple bait paths, or use the most
# effective bait path (preferably one which best isolates the fish).
  bestCatchPath:
  - Salmon Roe
# (TODO: Might change name)
# `predators` is for Fisher's Intuition. It is specified by one or more fish name, count pairs.
# Use `Item/Name` for the name. If the fish name has special characters, remember to properly escape it.
  predators:
    Bashful Batfish: 10
# If known, specify `Powerful` or `Precision` for the hookset to use under Patience "buff".
  hookset:
# If the Snagging buff is required, set `true`.
  snagging:
# This is required for spearfishing. Must be: `Small`, `Normal`, or `Large`.
  gig:
# While not visible at the moment, if the fish requires a folklore item, set `true`.
  folklore: false
# If the Fish Eyes buff is required, set `true`.
# (TODO: This may change to an integer representing the buff duration as many fish
#        are known to overlap)
  fishEyes: false
# The patch number the fish was introduced in.
# Use the format: `E.P` where E = expansion, and P = single-digit patch number.
  patch: 4.5
```