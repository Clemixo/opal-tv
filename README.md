# TV player pages

Static pages, each with an official embedded player, full screen, driven by its address.
No account, no cookie of their own, no data kept.

## YouTube: `index.html`

`index.html#v=<video id>&s=<start second>&a=<volume 0-100>&p=<1: paused>&n=<any number>`

Its title tells what it does: `tv|<state>|<video id>|<second>|<length>`.

A click on the page reaches the player (the button that skips an advert); a key gives the sound back.

## Twitch: `twitch.html`

`twitch.html#c=<channel>&a=<volume 0-100>&n=<any number>`

Its title tells what it does: `tw|<state>|<channel>`.

It starts without sound, and a key gives it. A click reaches the player: the answer to the warning of a channel.
