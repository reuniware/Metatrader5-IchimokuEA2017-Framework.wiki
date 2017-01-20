Welcome to the IchimokuEA2017 wiki!

Architecture

Local Machine (home) <--> Remote server : index.php <--> MySql Server

On local machine
- Metatrader 5
- IchimokuExperimental001.ex5

On remote server, index.php is IchimokuScanner.php
- IchimokuScanner.php has been renamed to index.php

Example of manual get requests
- https://ichimoku-ea.000webhostapp.com/
- https://ichimoku-ea.000webhostapp.com/?today=true
- https://ichimoku-ea.000webhostapp.com/?view_logs (shows logged IPs when the function is activated in the #define section)
- https://ichimoku-ea.000webhostapp.com/?view_rates (shows realtime financial markets bid and ask rates)
- https://ichimoku-ea.000webhostapp.com/?show_only_results (show detected trend results but not the detailed tables)
- https://ichimoku-ea.000webhostapp.com/?filter=aud (filters result for any financial instruments that contains aud here)
- https://ichimoku-ea.000webhostapp.com/?filter=eur (filters result for any financial instruments that contains eur here)
- https://ichimoku-ea.000webhostapp.com/?filter=eurusd (filters result for eurusd only here)

Example of requests sent by IchimokuExperimental001.ex5
- ?notification=
- ?upload_ssb_alert=
- ?reset_all=true (reset notification table and ssb_alert table)
- ?reset_notifications=true (reset notification table)
- ?reset_ssb_alerts=true (reset ssb_alert table)

