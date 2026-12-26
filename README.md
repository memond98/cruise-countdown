# Cruise Countdown (TV)

Countdown dashboard for our 2027 cruises, sized for a TV browser.

- TV view (default): `index.html`
- Two-cruise tablet view: `index.html#tablet`

Remote: left/right switch cruises, up/down step through days (shows port weather), Select opens ship details, Back closes them.
Weather (ports and Brantford) comes from Open-Meteo in the browser every 30 minutes.
The 5-day calendar strip reads `cal.json` (event titles and times only), which a Claude scheduled task rewrites every 3 hours.

Photos: Independence of the Seas by kees torn (CC BY-SA 2.0); Odyssey of the Seas by Oldih (CC BY-SA 4.0). Coastlines: Natural Earth.
