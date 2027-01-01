# BloodTube player page

`player.html` gives YouTube's embedded player a web address and relays messages
between it and the app that frames it. It stores nothing and holds no credentials.

Details go after `#` (`player.html#v=…`), so the web server never receives them:
`v` (video ID), `start` (seconds), `cc=1` (captions), `mute=1`.
