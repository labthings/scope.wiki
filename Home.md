LabThings is an open-source implementation of the W3C Web Things architecture, for **connecting and programming lab instrumentation**.

Lab instruments (or Things) can be **automatically discovered over any standard IP network**, and describe their functionality using a Thing Description. **HTTP and WebSocket APIs** are served by the instrument, allowing other devices on the same network to **interact with, respond to, or automate the instrument**.

Existing lab instruments can be adapted for Lab Things compatibility by using low cost devices such as Raspberry Pis or Arduino as intermediate "proxy" devices.

## For lab developers
* [x] Built on existing Web of Things standards
* [x] Easily build a network API out of existing instrument code
* [x] Bind properties _and actions (not yet implemented)_ to existing code, and automatically generate events for all interactions 
* [x] Built-in support for handling long running background tasks, including component locking for Async-safety
* [x] Automatically generate full, interactive documentation, including JSON schemas 
* [x] Automatically generate a standard Thing Description for whole-lab interoperability 
* [x] Websocket support out-the-box, _with automatic event broadcasting (not yet implemented)_
* [x] Built in Extension platform, for adding in instrumentation functionality, API views, and user interfaces 

## For lab users
* [x] Connect your lab using high availability, low-cost networking equipment, no proprietary connections
* [ ] Get a full, event-driven graphical overview of your lab
* [ ] Automatically react to instrument events, such as pausing experiments during high environmental temperature, or resuming after an interlock trip
* [ ] Easy experiment scripting using Python, JavaScript or graphically with Blocky
Automatic data and event backup using a low cost server such as a Raspberry Pi