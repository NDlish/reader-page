# reader-page

The public shell of the HQ Reader. `index.html` holds no data and no app code. With a GitHub token saved in the browser, it fetches the app and the day's readings from the private HQ repo.

The source of truth is `reader/loader.html` in HQ. Change the app there, not here; this page picks up changes on its own.
