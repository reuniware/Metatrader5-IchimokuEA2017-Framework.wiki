Welcome to the IchimokuEA2017 wiki!

Architecture

Local Machine (home) ------------> Remote PHP Server (IchimokuScanner.php) -------> MySql Server
--- Metatrader 5
------ IchimokuExperimental001.ex5

Example of manual get requests
http://ichimoku-ea.000webhostapp.com/
http://ichimoku-ea.000webhostapp.com/?today=true

Example of requests sent by IchimokuExperimental001.ex5
?notification=
?upload_ssb_alert=
?reset_all=true (reset notification table and ssb_alert table)
?reset_notifications=true (reset notification table)
?reset_ssb_alerts=true (reset ssb_alerts table)

