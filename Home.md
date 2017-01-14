Welcome to the IchimokuEA2017 wiki!

Architecture

Local Machine (home) <--> Remote server : index.php <--> MySql Server

On local machine
- Metatrader 5
- IchimokuExperimental001.ex5

On remote server, index.php is IchimokuScanner.php
- IchimokuScanner.php has been renamed to index.php

Example of manual get requests
- http://ichimoku-ea.000webhostapp.com/
- http://ichimoku-ea.000webhostapp.com/?today=true
- http://ichimoku-ea.000webhostapp.com/?filter=eurusd

The filter request works if you uncomment the code that shows the notifications in IchimokuScanner.php

Example of requests sent by IchimokuExperimental001.ex5
- ?notification=
- ?upload_ssb_alert=
- ?reset_all=true (reset notification table and ssb_alert table)
- ?reset_notifications=true (reset notification table)
- ?reset_ssb_alerts=true (reset ssb_alerts table)

