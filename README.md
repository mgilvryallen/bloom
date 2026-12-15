# Bloom

A meadow of what's flowering near you this week, grown from people's iNaturalist sightings. Plants seen in flower lately bloom bright, ones that usually flower now bloom pale, and buds show what's coming.

**Use it:** https://mgilvryallen.github.io/bloom/

- Starts in Ashland, Oregon. Tap the place name to pick any town, park or valley in the world, or the place you are now.
- Each plant is drawn by its family: daisies for the aster family, spikes for lupines and penstemons, little bells for manzanita, umbrellas for the carrot family, catkins for oaks and silktassel. Its color comes from a photo of it where one is openly licensed.
- Tap a flower for its name and what it's doing. Tap the sky for the details: how many are flowering, what's coming, a chart of the year's bloom here, and the plants with photos and links to iNaturalist.
- In the quiet months the meadow shows last season's dry stems and what's in bud next, so it never sits empty.
- The sky follows the time of day where the place is, and the grass greens and browns with the local bloom season.
- Now and then a butterfly, bee or hummingbird seen near that place this month stops at a flower. It's rare on purpose. Add `?visit=any` to the link to call one up sooner.
- To link straight to a place, add its latitude and longitude: `mgilvryallen.github.io/bloom/#42.1946,-122.7095`.

## Put it on your phone

- **iPhone:** open the link in Safari, tap Share, then **Add to Home Screen**.
- **Android:** open it in Chrome, tap the menu, then **Install app** (or **Add to Home screen**).

It then opens like a regular app. Offline it shows the last meadow it loaded.

## Where the flowers come from

Everything comes from [iNaturalist](https://www.inaturalist.org), from people posting the plants they find, read straight from its public API (no key needed). Grasses and sedges are left out.

- **Seen in flower lately:** flowering plants posted near the place in the last two weeks (within 25 km, widened to 60 or 120 km where sightings are few) that someone tagged as flowering, or that were seen in the months they usually flower.
- **Usually in flower now:** plants posted near the place at this time of year in past years whose flowering season is now.
- **Coming soon:** plants whose flowering starts next month, or that people have tagged in bud this month.
- A plant's flowering months come from people's "Flowers" and "Flower Buds" tags on sightings within about 400 km.

The app asks iNaturalist one question a little over a second apart, as it asks of apps, and keeps the answers on your phone for a few hours (sightings) to two weeks (flowering months), so most opens ask nothing new. Photos belong to the people named under them and are only shown when they carry a Creative Commons license. Place names typed in the search are looked up on [OpenStreetMap](https://www.openstreetmap.org/copyright) through komoot's free [Photon](https://photon.komoot.io) search, which sends it what you type. When Photon can't be reached, the search asks [Open-Meteo's](https://open-meteo.com/en/docs/geocoding-api) place names instead.

## Make your own copy

Click **Use this template** on GitHub, change `DEFAULT_PLACE` in `index.html` to your own place, then go to **Settings → Pages**, set the source to the `main` branch, and GitHub hosts it for free at `your-username.github.io/bloom/`. No build step.

Made by [M'Gilvry Allen](https://mgilvryallen.com).
