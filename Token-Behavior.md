# Access and refresh token
TeachUA uses JWT for access and refresh tokens.
- Access token - short-lived (30 minutes)
- Refresh token - long-lived (3-7 days)
## API
Use `/signin` endpoint to login and get tokens:

![image](https://user-images.githubusercontent.com/77672827/220295020-bc90328a-c85d-4b59-96c4-de856d9a26e5.png)

Then you can use ACCESS token as Bearer in Authorization Header to make requests to secured endpoints:

![image](https://user-images.githubusercontent.com/77672827/220296875-bcd7cf47-1191-45ba-89a7-c5f5ef3f7e4c.png)

After 30 minutes ACCESS token will expire. But you can get new valid ACCESS token without relogin.
 
Use `/token/refresh` endpoint with REFRESH token in request body:

![image](https://user-images.githubusercontent.com/77672827/220299630-26204550-26f5-498c-986c-0c854bbf0368.png)

**!Important** 
After that REFRESH token from _request body_ will be revoked (as refresh tokens are disposable), but in _response body_ you will get new valid REFRESH token to make this process again.
That means:
- You can even never login again, if you refresh periodically. 
- Only if REFRESH token expires you should relogin.

Use `/token/revoke` endpoint to revoke REFRESH token manually:

![image](https://user-images.githubusercontent.com/77672827/220302958-0c385adf-2da2-48d2-a310-bc7e81a250e1.png)

200 status means it was revoke successfully. _Now you have to login again._

## Frontend
Login:

![image](https://user-images.githubusercontent.com/77672827/220303817-7ede17e8-49a1-433f-98df-d36c1c86cf51.png)

After that ACCESS token will be refresh automatically in Axios response interceptor.
- Documentation: https://axios-http.com/docs/interceptors
- Or see WithAxios component in TeachUAClient

**!Important** 
If you do not act on website during REFRESH token life time, token will expire and revoke automatically. Then relogin is required.