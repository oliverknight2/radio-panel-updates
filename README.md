# Radio panel updates

A home radio panel fetches its stations and firmware from here.

- **To change the stations**, edit `stations.json`. There can be 1 to 7. A station with an empty `url` is greyed out. The panel picks up a change within about 6 hours, once the radio is off. If the file has a mistake in it, the panel keeps the stations it has.
- `version.json` and `firmware/` are written by the release script. Don't edit them by hand.
