Gradual releases let us turn on a change for users in certain countries, and add more countries later, without shipping a new version of SikhiToTheMax desktop.

A release is a small function in the desktop app. The API decides **where** it runs; the app decides **what** it does. Each release runs **at most once per install**.

---

## How it works

```
App launch
  │
  ├─ Have all releases already run on this install? ──yes──▶ do nothing (no request)
  │
  no
  ▼
GET /config/desktop  ──fails / offline / no country──▶ do nothing, try again next launch
  │
  ▼
{ "country": "US", "releases": { "<release-id>": { "countries": ["US", "CA", "GB"] } } }
  │
  ▼
For each release that hasn't run yet:
  ├─ country not listed (or release disabled) ──▶ skip, check again next launch
  └─ country listed ──▶ run it, mark it done (hasRun), send an analytics event
```

- A release is only marked done once it has run in a listed country. Users elsewhere are checked on every launch, so adding their country to the list releases it to them on their next launch.
- Once a release has run, it never runs again on that install, even if the list changes later. Removing a country doesn't undo it.
- When every release has run, the app stops calling the API. A later app version that adds a new release starts calling it again.
- If the API can't be reached, nothing changes and nothing is marked done.

### Where the country comes from

The API works out the caller's country, and the app never sends it:

1. A country header from a CDN or the ingress (`CF-IPCountry` or `X-Country-Code`), if one is present.
2. Otherwise, an offline lookup of the request IP with `geoip-lite` (MaxMind GeoLite data bundled with the package). The IP isn't stored.

If neither gives a country, `country` is `null` and no release runs. Codes are ISO 3166-1 alpha-2, e.g. `US`, `CA`, `GB`, `IN`.

---

## Changing where a release runs

The country lists live in **sttm-api**, in `src/desktop-config/desktop-releases.json`, keyed by release id:

```json
{
  "eng-translation-default-v1": {
    "countries": ["US", "CA"]
  }
}
```

| Field | Meaning |
|---|---|
| `countries` | Country codes the release runs in. `"*"` means everywhere. |
| `disabled` | Optional. `true` pauses the release (see below). |

### Pausing a release

Set `"disabled": true` to stop a release from reaching anyone new, e.g. if something is wrong with it:

```json
{
  "eng-translation-default-v1": {
    "countries": ["US", "CA", "GB"],
    "disabled": true
  }
}
```

- **Users who haven't got it yet** don't get it, even in a listed country. It stays "not done" for them.
- **Users who already got it** keep the change. Pausing doesn't undo a release.
- **Removing `disabled`** resumes it, and the users who hadn't got it yet get it on their next launch.

It works like emptying `countries`, but keeps the list, so resuming is a one-line change.

The file is bundled into the API build, so a change needs an **API deploy**, not a desktop release.

`GET /config/desktop` returns this file along with the caller's country. It's rate-limited like the other desktop routes and is never cached, because the answer depends on the caller.

---

## Adding a new release

1. **Desktop:** add an entry to `www/main/gradual-releases/releases.js`. `run` gets the app's global store and returns whether it changed anything.

   For example, a release that moves users still on the default English translation to a new source:

   ```js
   {
     id: 'eng-translation-default-v1',
     run: (globalState) => {
       const { translationEnglishSource } = globalState.getState().userSettings;
       if (translationEnglishSource !== 'bdb') return false;
       globalState.getActions().userSettings.setTranslationEnglishSource('pss_simple');
       return true;
     },
   },
   ```

2. **API:** add the same id to `desktop-releases.json` with its countries.
3. Ship the desktop version, then deploy the API change. The order doesn't matter much: an app that doesn't know an id ignores it, and a release with no entry in the config doesn't run.

---

## Analytics

Every release that runs sends one event through the app's analytics:

| Action | Category | Label | Value |
|---|---|---|---|
| `applied` | `gradual-release` | Release id | `changed` or `unchanged` |

---

## Testing locally

A local API can't find a country for `localhost`, so the app can send one in development:

1. Run the API locally and point `API_ENDPOINT` at it in both `www/main/common/constants/api-urls.js` and `www/main/api-config.js`. **Don't commit this.**
2. Start the app with a test country:

   ```sh
   STTM_TEST_COUNTRY=US npm start
   ```

   `STTM_TEST_COUNTRY` only works when `NODE_ENV=development`, which `npm start` sets.
3. To run a release again, quit the app, remove `gradualReleases` from `user-preferences.json`, and put back any setting the release changed in `user-data.json`.

Cases worth checking for each release:

| Case | Expected |
|---|---|
| Listed country, condition met | Changed, marked done |
| Listed country, condition not met | Not changed, marked done |
| Country not listed | Not changed, not marked done |
| Country added to the list later | Changed on the next launch |
| User changes the setting back afterwards | Not changed again, no API request |
| API down or offline | Nothing changes, tried again next launch |

To check the API directly:

```sh
curl -H 'X-Country-Code: US' http://localhost:1337/config/desktop
```

---

## Code

| Part | Location |
|---|---|
| Endpoint | sttm-api `src/desktop-config/desktop-config.controller.ts` |
| Country lookup | sttm-api `src/desktop-config/country.ts` |
| Country lists | sttm-api `src/desktop-config/desktop-releases.json` |
| Runner (fetch, checks, `hasRun`, analytics) | sttm-desktop `www/main/gradual-releases/index.js` |
| Release definitions | sttm-desktop `www/main/gradual-releases/releases.js` |
| Started from | sttm-desktop `www/main/desktop_index.js` |
