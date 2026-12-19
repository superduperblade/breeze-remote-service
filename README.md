# breeze-remote-service

Breeze OS phone web remote.

The remote control server is implemented in the **Breeze Launcher** repository at
`packages/apps/BreezeLauncher` (`org.breeze.launcher.remote.BreezeWebRemoteServer`),
because it runs inside the always-on HOME process and shares the launcher's
platform-signed `INJECT_EVENTS` permission.

- Listens on `0.0.0.0:8088` (HTTP, local network only).
- Serves a phone-friendly remote page at `http://<TV-IP>:8088/` with D-pad/OK,
  Back, Home, Menu, Play/Pause, Previous/Next, Volume +/- and Mute buttons.
- Endpoints: `GET /key?code=<Android KeyEvent keycode>`, `GET /app?name=wholphin|jellyfin`,
  `GET /status`.
- The TV IP and URL are shown in Breeze Settings > Phone web remote; the server
  can be restarted there.
- Key events are injected through `InputManager.injectInputEvent` (hidden platform
  API, reflection) using the platform-signed `android.permission.INJECT_EVENTS`.
