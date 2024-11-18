## Steps to include user claims in id_token

1. Login to the Admin UI of the auth server (https://{auth-server-hostname}/admin).
2. Using the left menu, go to `Auth Server ---> Auth server properties`.
3. Add `jansInclClaimsInIdTkn` to `Dynamic Registration Custom Attributes` filed.

![image](https://github.com/user-attachments/assets/163637c3-eb6e-4c4e-bd6d-9fc136779e62)

## Including the claims to the token

To include the claims to token
1. Go to `Schema ---> person`
2. Change the `Status` of the attribute to `Acive`.

![image](https://github.com/user-attachments/assets/8f27452e-25dd-43ca-8ea3-936f5ebbdc3b)
