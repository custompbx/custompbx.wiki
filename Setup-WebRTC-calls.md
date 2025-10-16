## Setup WebRTC calls

Button to open WebRTC phone can be found in the header. First click will load it - next click will do show/hide of the started instance.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/b283128f-2f88-4b51-8d10-ab7fcc4efb4c" />

***

To reload/restart the phone with config use reload button in the pnone window header.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/52c41ef9-ecf5-4736-b947-cf1d3b866619" />

***

To make it works first - Users Ditrectory needs to be be imported/created:

<img width="450"  alt="image" src="https://github.com/user-attachments/assets/d78a1991-abe5-4a3c-bd9c-488d57747c11" />

***

Also sofia profile is need to be configured for wss or loaded verto module with proper config.

When Directory and Sovia/Verto configured time to confugure current web user WebRTC phone in settings. Open it via header gear button: 

<img width="400" alt="image" src="https://github.com/user-attachments/assets/f384af54-360c-4ef2-b65b-aefe315d7884" />

***

Here in Web users and choose proper user.
It will show seetings you need to set up:
1. choose directory user
2. choose phone lib to use (SIP.js for sofia sip and Verto for verto )
3. and set proper wss url
4. add stun server (optional)

<img width="450"  alt="image" src="https://github.com/user-attachments/assets/f2af2290-1ecd-425d-8511-8387d2a739eb" />

***

Finally press the phone button and see the dialer interface - if SIP.js used there will be red/green button for register or unregister

***

⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️

IF YOU ARE USING SELF-SIGHNED CERTS:

open wss link freeswitch listening in browser replacing wss to https and allow the certs

⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️

***

Done!

<img width="330" alt="image" src="https://github.com/user-attachments/assets/804e276f-615a-4d17-9a8a-20e63db377ac" />

***
