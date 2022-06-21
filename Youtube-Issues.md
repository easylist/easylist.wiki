# Youtube Ads showing (pre roll and mid roll)
***

**Chrome/Brave:**
1. **Chrome/Brave:** Clearing Cache, cookies in `chrome://settings/clearBrowserData`
   - In Firefox: `about:preferences#privacy` click `Clear history`.
1. **Chrome/Brave:**  `chrome://net-internals/#dns` -> Clear host cache
1. **Chrome/Brave:** `chrome://net-internals/#sockets` -> Select Close idle sockets, and click Flush socket pools
1. **Chrome/Brave:** `chrome://settings/onStartup` -> Open New Tab on startup (to prevent loading caching on startup)
1. Add the filter rules from below into your Browser/extension. (See the headings, uBlock Origin, Brave and Adblock Plus)
1. Refresh the Youtube website, and re-login (since clearing cookies)
1. Once these are done ^. Hopefully the youtube ads are gone 


**uBLock Origin:**
1. Ensure `"Suspend network activity until all filter lists are loaded"` is unchecked.
1. `uBO menu` -> `Open Dashboard` -> `Filterlists`.
1. Click on `Purge` all cache, and then `Update now`.
1. Click on `My filterlists` Tab.
1. Add the following filter rules (one rule per line).
   - Or alternatively just add Fanboy Annoyances filter List, which has these rules.

```
||music.youtube.com^$csp=worker-src 'none'
||www.youtube.com^$csp=worker-src 'none'
youtube.com##+js(json-prune, 2.playerResponse.adPlacements playerResponse.adPlacements playerResponse.playerAds adPlacements playerAds)
youtube.com##+js(json-prune, 2.playerResponse.adPlacements)
youtube.com##+js(json-prune, playerResponse.adPlacements)
youtube.com##+js(json-prune, playerResponse.playerAds)
youtube.com##+js(set, ytInitialPlayerResponse.adPlacements, null)
```

**Brave:**
1. Open `brave://adblock`
1. Add the following rules (one rule per line).
   - Or alternatively just add Fanboy Annoyances filter List via `brave://adblock`, which has these rules.

```
||music.youtube.com^$csp=worker-src 'none'
||www.youtube.com^$csp=worker-src 'none'
youtube.com##+js(json-prune, 2.playerResponse.adPlacements playerResponse.adPlacements playerResponse.playerAds adPlacements playerAds)
youtube.com##+js(json-prune, 2.playerResponse.adPlacements)
youtube.com##+js(json-prune, playerResponse.adPlacements)
youtube.com##+js(json-prune, playerResponse.playerAds)
youtube.com##+js(set, ytInitialPlayerResponse.adPlacements, null)
```

**Adblock Plus:**
1. `ABP menu` -> `Cog icon` -> `Advanced Tab`.
1. Click on Update `All Filters lists`.
1. Add the following filter rules into (one rule per line) `My filter list`:

```
||music.youtube.com^$csp=worker-src 'none'
||www.youtube.com^$csp=worker-src 'none'
youtube.com#$#json-prune '2.playerResponse.adPlacements playerResponse.adPlacements playerResponse.playerAds adPlacements playerAds'
youtube.com#$#json-prune '2.playerResponse.adPlacements'
youtube.com#$#json-prune 'playerResponse.adPlacements'
youtube.com#$#json-prune 'playerResponse.playerAds'
youtube.com#$#override-property-read ytInitialPlayerResponse.adPlacements null
```

**Brave Android:**
1. Clearing the cache via `Settings` ->` Privacy and security` and `Clear browser data`.


# Comments not loading / Blank page
***

1. **Chrome/Brave:** Clearing Cache, cookies in `chrome://settings/clearBrowserData` 
   - In Firefox: `about:preferences#privacy` click `Clear history`.
1. **Chrome/Brave:** `chrome://net-internals/#dns` -> Clear host cache
1. **Chrome/Brave:** `chrome://net-internals/#sockets` -> Select Close idle sockets, and click Flush socket pools
1. Close all Browser windows, and restart Browser.
1. Open youtube, and re-sign in (since the cookies were cleared).

# Still having issues?
***

1. Start a clean browser profile, and reinstall adblock extension in the new profile (if applicable).
1. Test with/without a VPN
1. **Chrome/Brave:** Try disabling hardware acceleration via `chrome://settings/system` 
   - In Firefox: `Menu, Options, General. Untick Performance and Untick hardware acceleration`
1. Disable all extensions, just in case its an extension causing the issue.
1. Open any support tickets on 
  - https://forums.lanik.us/
  - https://github.com/uBlockOrigin/uAssets/issues/7636
  - https://community.brave.com/ 

(with the steps you have done, screenshot of the issue and any other directions followed, which extensions installed)