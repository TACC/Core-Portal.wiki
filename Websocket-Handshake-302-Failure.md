## Problem

An error like `WebSocket connection to 'wss://cep.dev/ws/notifications/' failed: Error during WebSocket handshake: Unexpected response code: 302` (Edge v87) prevents Portal UI from dynamically updating based on websocket notifications.

## Solutions

### A. Review Browser Security

Your browser's security settings may be the culprit.

<details><summary>Edge</summary>

![Edge Setting to Fix Websocket 302 Error](https://user-images.githubusercontent.com/62723358/110175137-e2fa8e80-7dc6-11eb-8aa7-8da94aceb629.png)

</details>