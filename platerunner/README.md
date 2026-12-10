# PlateRunner

One screen that shows your 3D printers: live status, cameras, temperatures, loaded filament and print history.

After installing, start the app and open **PlateRunner** from the sidebar. The first time, it asks you to choose a password. Then go to **Settings** to add your printers.

Inside the Home Assistant sidebar you are never asked for the password. It is asked once on each phone, computer or TV that opens PlateRunner directly at `http://<this machine's address>:8080` (including the full-screen camera wall at `/wall`). If you forget it, open PlateRunner from the sidebar and set a new one under **Settings**.

Cameras: a Snapmaker U1 needs nothing extra. A Bambu Lab printer needs **LAN Only Liveview** switched on at the printer's screen (this is not LAN-only mode, and Bambu Handy keeps working). While Bambu Handy is showing the camera, PlateRunner's video waits.

Your settings and print history are stored with the app.
