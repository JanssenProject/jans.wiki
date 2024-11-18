## Steps to include user claims in id_token

1. Login to the Admin UI of the auth server (https://{auth-server-hostname}/admin).
2. Using the left menu, go to `Auth Server ---> Auth server properties`.
3. Add `jansInclClaimsInIdTkn` to `Dynamic Registration Custom Attributes` filed.

![image](https://github.com/user-attachments/assets/163637c3-eb6e-4c4e-bd6d-9fc136779e62)

## Including the claims to the token

To include the claims to token
1. Go to `Schema ---> person`
2. Change the `Status` of the attribute to `Active`.
3. Note `oxAuth claim name`. This is the claim-name used inside token.

![image](https://github.com/user-attachments/assets/4b50f22c-f34f-4821-926a-51333926f7e8)

4. Now go to `Users` menu and open the user and add the claim and its value.

![image](https://github.com/user-attachments/assets/ad8217fa-6a4a-4f4f-b994-dd3ba7eef680)

5. To include the claims in the token we will include them in the profile scope. 
 
5.a. Enable `profile` as the `Default Scope`.
5.b. Include the the claims in the claim field.

![image](https://github.com/user-attachments/assets/2c57acb2-f46d-4709-be2a-886541150ff0)

6. On registering OIDC client using tarp add the `profile` scope and `openid`.

![image](https://github.com/user-attachments/assets/61278b7b-c877-4536-b85f-02d760e56b0a)

7. Use the client to generate the token.
