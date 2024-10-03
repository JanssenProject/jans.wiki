
## One step flow

![One](https://github.com/user-attachments/assets/66909faa-fd2d-44b5-844d-bd5e3845a174)

```
title Super Gluu One Step flow with FIDO

actor Person
participant RP
participant Auth Server
participant DB
participant Device Keystore
participant Super Gluu
participant Auth Script
participant Fido2 Server

RP->Auth Server: Request authorization with acr=super_gluu
Auth Script->DB: Check if there are enrollment for app
Auth Script->Auth Script: Generate QR code with {'app': 'client_redirect_uri', 'issuer': 'fido2_issuer', 'state': 'session_id', 'created': 'iso_date_time'}

alt Super Gluu part
Person->Super Gluu: Start App
Super Gluu<->Auth Script: Scan QR cosde
alt attestation flow
Super Gluu->Fido2 Server: Start enrollmet with parameters: application, session_id
Fido2 Server->Super Gluu: Check response status and parse response
Super Gluu->Device Keystore: Generate key
Super Gluu->Fido2 Server: Finish enrollment with parameters: tokenResponse
Fido2 Server->Fido2 Server: Store unfinished (not associated with user) attestation entry with expiration 120 seconds
Fido2 Server-> Super Gluu: Check response status and challenge
else assertion flow
Super Gluu->Fido2 Server: Start assertion with parameters: keyhandle, application, session_id
Fido2 Server->Super Gluu: Check response status and parse response
Super Gluu->Device Keystore: Load private key
Super Gluu->Fido2 Server: Finish assertion with parameters: tokenResponse
Fido2 Server-> Super Gluu: Check response status and challenge
end
Fido2 Server->DB: Update session specified in session_id. Set session parameters: session_custom_state (approved/declined), super_gluu_u2f_device_id, super_gluu_u2f_device_dn, super_gluu_u2f_device_user_inum, super_gluu_u2f_device_enroll, super_gluu_u2f_device_one_step
end

alt Check session data periodically
Auth Script<->DB: Check session session_custom_state state
alt registartion flow
Auth Script<->Auth Script: Validate or register user/pasword
Auth Script<->Auth Server: Associated unfinished attestation entry with user
Auth Script<->Auth Server: Finish registration if session_custom_state is approved and other session parameters are valid
else authentication flow
Auth Script<->Auth Server: Find user by keyhandle and do him authentication
Auth Script<->Auth Server: Finish authentication if session_custom_state is approved and other session parameters are valid
end
Auth Script<->Auth Server: Reset flow step if session timeout
Auth Server->RP:code
end
```


## Two step flow

![Two](https://github.com/user-attachments/assets/3eec3e36-0bd6-45c7-951d-06b62a8a2a3a)

```
title Super Gluu Two Step flow with FIDO

actor Person
participant RP
participant DB
participant Auth Server
participant Device Keystore
participant Super Gluu
participant Auth Script
participant Fido2 Server

RP->Auth Server: Request authorization with acr=super_gluu
Auth Server->Auth Script: Validate user/pasword
Auth Script->DB: Check if there are enrollment for app
alt authentication flow if user has enrolled devices
Auth Script->Auth Script: Generate QR code with {'username': 'user_id', 'app': 'client_redirect_uri', 'issuer': 'fido2_issuer', 'method': 'authenticate', 'state': 'session_id', 'created': 'iso_date_time'}
Auth Script->Auth Script: Send push message to all enrolled devices with QR code data
else enrollment flow
Auth Script->Auth Script: Generate QR code with {'username': 'user_id', 'app': 'client_redirect_uri', 'issuer': 'fido2_issuer', 'method': 'enroll', 'state': 'session_id', 'created': 'iso_date_time'}
end

alt Super Gluu part
Person->Super Gluu: Start App
Super Gluu<->Auth Script: Scan QR cosde / Get Push message
alt attestation flow
Super Gluu->Fido2 Server: Start enrollmet with parameters: username, application, session_id, enrollment_code (optional)
Fido2 Server->Super Gluu: Check respnse status and parse response
Super Gluu->Device Keystore: Generate key
Super Gluu->Fido2 Server: Finish enrollment with parameters: username, tokenResponse
Fido2 Server-> Super Gluu: Check response status and challenge
else assertion flow
Super Gluu->Fido2 Server: Start assertion with parameters: username, application, session_id
Fido2 Server->Super Gluu: Check response status and parse response
Super Gluu->Device Keystore: Load private key
Super Gluu->Fido2 Server: Finish assertion with parameters: username, tokenResponse
Fido2 Server-> Super Gluu: Check response status and challenge
end
Fido2 Server->DB: Update session specified in session_id. Set session parameters: session_custom_state (approved/declined), super_gluu_u2f_device_id, super_gluu_u2f_device_dn, super_gluu_u2f_device_user_inum, super_gluu_u2f_device_enroll, super_gluu_u2f_device_one_step
end

alt Check session data periodically
Auth Script<->DB: Check session session_custom_state state
Auth Script<->Auth Server: Finish authentication if session_custom_state is approved and other session parameters are valid
Auth Script<->Auth Server: Reset flow step if session timeout
Auth Server->RP:code
end
```