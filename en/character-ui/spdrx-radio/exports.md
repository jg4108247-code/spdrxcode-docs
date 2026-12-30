---
description: "Active client exports and events for spdrx_radio."
icon: code
---

# `spdrx_radio` Exports & Events

## Client Exports (Active)

```lua
exports['spdrx_radio']:setRadioChannel(channel)
local ch = exports['spdrx_radio']:getRadioChannel()
exports['spdrx_radio']:setRadioVolume(70) -- 0..100
local anim = exports['spdrx_radio']:getCurrentAnim()
exports['spdrx_radio']:setCurrentAnim('radio3')
exports['spdrx_radio']:previewAnimation('radio1')
local gps = exports['spdrx_radio']:isGpsEnabled()
exports['spdrx_radio']:setGpsEnabled(true)
exports['spdrx_radio']:toggleGps()
```

## Active Events

* **Server:** `tokkyo_radio:setName`, `setChannel`, `setTalking`, `sendPing`, `clearPing`.
* **Client:** `tokkyo_radio:updateChannelPlayers`, `updateChannelBlips`, `receivePing`, `removePingBySrc`, `clearAllPings`, `localChannelSync`, `gpsToggled`, `setAnim`, `previewAnim`, `stopPreview`.
