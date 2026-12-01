# Set up WebRTC calls

The phone in CustomPBX uses FreeSWITCH for signaling and media. Configure the FreeSWITCH account and secure listener first, then associate them with the web user.

## 1. Prepare the FreeSWITCH side

1. Import an existing **Directory** domain and user or create the domain and extension in CustomPBX. Use the Directory identity the phone should register or sign in as.
2. For **SIP.js**, configure and start a Sofia SIP profile with a **WSS** listener. For **Verto**, load `mod_verto` and configure its secure WebSocket listener. A Verto profile can use distinct **Secure** values for `bind-local` entries.
3. Use a hostname and port reachable from the user's browser. Set the FreeSWITCH listener's TLS certificate for that hostname. For either phone library the URL is the FreeSWITCH endpoint. The CustomPBX API endpoint is documented separately. [Configuration API](Configuration-API)

For a local test with a self-signed certificate, open the FreeSWITCH listener address in the browser using `https://` in place of `wss://`, with the same hostname and port. Accept the certificate for that installation and then reopen the phone. For a shared installation, configure a certificate trusted by the clients.

## 2. Associate the web user

Open **Settings** with the gear in the header. In **Web users**, select the web account that will use the phone.

1. Select the **Directory user**.
2. Choose **SIP.js** for a Sofia listener or **Verto** for a Verto listener.
3. Set **WebSocket for Sip.js** or **WebSocket for Verto** to the corresponding FreeSWITCH WSS URL.
4. Enter a **STUN** override if the browser should use a different STUN server. Save the changes.

<img width="450" alt="Web user directory, phone library, and WebSocket settings" src="https://github.com/user-attachments/assets/f2af2290-1ecd-425d-8511-8387d2a739eb" />

## 3. Open and test the phone

Select the phone icon in the header. It opens the dialer and starts the phone. Subsequent clicks show or hide the dialer. If you change the selected Directory user or WSS URL, use the phone window's restart control to reload the settings.

<img width="400" alt="Phone icon in the CustomPBX header" src="https://github.com/user-attachments/assets/b283128f-2f88-4b51-8d10-ab7fcc4efb4c" />

Allow browser microphone access. In SIP.js the register control shows the registration state. Register if needed and place a call to a known internal extension.

| Symptom | What to check |
| --- | --- |
| Connection or certificate error | Check the FreeSWITCH listener URL, the published port, and whether the browser trusts the certificate for that hostname. |
| The socket connects but sign-in or registration fails | Check the selected Directory user, the matching Sofia or Verto profile, and whether the switch can load the managed Directory. |
| The call connects without audio | Check browser microphone permission and reachability of the configured RTP ports. Check the switch's advertised addresses and STUN configuration for clients behind NAT. |

<img width="330" alt="CustomPBX browser dialer" src="https://github.com/user-attachments/assets/804e276f-615a-4d17-9a8a-20e63db377ac" />
