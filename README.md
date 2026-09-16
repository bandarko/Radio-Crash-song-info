# Radio Crash — Song Info

Public source and documentation for the **Radio Crash “Sada svira” / song info display** used on the Radio Crash website.

The project reads the current song from the Radio Crash stream, separates artist and title information, and displays it in the website interface. It can also build an external song link and is prepared for Discogs artwork lookup when Discogs access is provided securely.

## What it does

- polls the Radio Crash stream for the currently playing song every 12 seconds
- uses the JSON statistics endpoint first, with the plain-text current-song endpoint as fallback
- parses `Artist - Title` metadata
- displays **Sada svira** in a top badge and in the player/footer area
- supports cover artwork in the desktop badge
- can search Discogs when a token is supplied securely
- falls back to a YouTube search link when no Discogs result is available
- includes responsive styling for the Radio Crash website header, logo and song information

## Repository structure

```text
files/
├── index.html          # Simple test/demo page
├── css/
│   └── styles.css      # Radio Crash song-info and header styling
└── js/
    └── script.js       # Current-song polling, parsing and link/cover logic
```

## Radio Crash endpoints

The JavaScript reads the current track from:

```text
https://live.radiocrash.net/stats?json=1&sid=1
https://live.radiocrash.net/currentsong?sid=1
```

The statistics endpoint is attempted first. The text endpoint is used as a fallback.

## Discogs and API credentials

The public source intentionally contains **no Discogs API token**.

Do not place private API tokens or other credentials directly in public JavaScript. For production use, Discogs access should be handled through a server-side proxy or another mechanism that keeps credentials outside the browser and outside this public repository.

With no Discogs token configured, the script continues to display the current song and uses a YouTube search as the external-link fallback.

## Integration notes

The production Radio Crash site contains WordPress/Vice-theme-specific elements such as `#qwPlayer`, `#qwPlayerAuthor` and `#qwLogo`. The included CSS and JavaScript therefore contain selectors and positioning intended for the Radio Crash website rather than a generic standalone player.

`index.html` is a small test page showing the expected file layout and basic DOM elements. It is not a complete copy of the Radio Crash website.

## Security

No passwords, stream administration credentials or private API tokens should be committed to this repository.

## Radio Crash

Radio Crash — Zagreb, Croatia  
https://www.radiocrash.net

Independent radio since 1986.