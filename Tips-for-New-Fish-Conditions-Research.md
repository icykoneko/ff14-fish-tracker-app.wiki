Since I actively maintain the database, the site itself should always have up-to-date information regarding a fish's time and weather restrictions. But when a new patch is released, I typically will either give it a week, or may select windows that make the site less useful for those actively testing for new windows. So to aid with this, I've created a special console only feature called `CarbyUtils`.

# CarbyUtils.setFishConditions

The `setFishConditions` function is very similar to how I actively manage minor adjustments to the existing database. This function will only adjust the weather and time restrictions, but I may decide to add more options in the future. Please, if you are reading this, you must follow the instructions exactly. This feature is not intended for normal users and if used incorrectly, may break the site, requiring you to refresh the page.

As an example, let's say I want to adjust the conditions for Cupfish to be Clear Skies -> Rain, only between 0800 and 1600. In the developer console, type:

```javascript
CarbyUtils.setFishConditions("Cupfish", {
  previousWeatherSet: ["Clear Skies"],
  weatherSet: ["Rain"],
  startHour: 8, endHour: 16} )
```

The page will immediately update the information for Cupfish and recompute uptime, windows, etc. (Please remember, unless you had Cupfish included in the filter, it may not be displayed, but as soon as you do include it, it will have the adjusted information.)

You **must** use the **English** names for the fish and weather types. For `previousWeatherSet` and `weatherSet`, you **must** use an array, even if it's just one weather pattern.  All of the fields are optional; however, omitting a field is not the same as making it blank.

For reference, here are the English names of weather types:

* "Clear Skies"
* "Fair Skies"
* "Clouds"
* "Fog"
* "Wind"
* "Gales"
* "Rain"
* "Showers"
* "Thunder"
* "Thunderstorms"
* "Dust Storms"
* "Heat Waves"
* "Snow"
* "Blizzards"
* "Gloom"
* "Umbral Wind"
* "Umbral Static"
* "Moon Dust"
* "Astromagnetic Storm"

You can always obtain the list of supported names by calling: `_(DATA.WEATHER_TYPES).map(x => x['name_en'])`