## Two-Factor Authentication
### Main Components
* We used cookie session
* We used TOTP token generator and send to SMS
* We also used based32-decode to decode secret key

## How we implemented
1. Created components for user login/logout interface
2. Created functions that control the authentication flow
3. In the backend, we have endpoint that checks the user credentials if provided 
4. If credentials are correct, we store his credentials like user in a session cookie
5. We will also use the TOTP token generator and store this as session key then send to the user
6.

