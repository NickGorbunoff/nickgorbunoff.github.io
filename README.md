# Personal website

A personal website with a brief introduction and links to GitHub, LinkedIn, and email.

The site uses HTML, CSS, a small script for the copyright year, and an official Spotify iframe. There is no build step.

To be continued.

## Change the monthly Spotify selection

1. In Spotify, open the public album, playlist, or track and use **Share → Embed**. Copy the iframe's `src` into the existing iframe in `index.html`. Update the iframe's `title` and the fallback link's text and URL to match.
2. Set the label to **Album of the month**, **Playlist of the month**, or **Track of the month**. Update the displayed month and the `datetime` value (`YYYY-MM`). To add a personal note, insert a paragraph between the date and the iframe.
3. Use `height="152"` for audio tracks. In testing, Spotify’s 152 px album and playlist players showed a track list. The native `height="80"` layout hides the scrollable list for those two types, but Spotify still displays the current song beside the cover and playback controls.
