https://github.com/JanssenProject/jans/issues/9180 

The ID token will contain a claim called AMR: 
`amr = {"authn_method":"passkey","credential_used":"......."}`

The agama bridge script will ensure that the fido credential information is populated in the AMR field

![image](https://github.com/user-attachments/assets/57e3ac64-a18f-4319-84e1-06e216457dfb)
