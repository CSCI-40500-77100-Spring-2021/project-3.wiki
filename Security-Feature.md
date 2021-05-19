## Two-Factor Authentication
### Main Components
* Interface to capture user input
* Endpoint in the backend to process user input 
* We used cookie session
* We used TOTP token generator and send to SMS
* We also used based32-decode to decode secret key

## Implementation Process
1. Created components for user login/logout interface
2. Created functions that control the authentication flow
3. In the backend, we have endpoint that checks the user credentials if provided 
4. If credentials are correct, we store his credentials like user in a session cookie
5. We also use the TOTP token generator and as one-time password then send to user as SMS
6. We also set up a time out for duration this one time password will be valid for at 30 seconds
7. Once the user inputs the 6 digit one-time password, we stored this as session key
8. Also if after no activity for 15 minutes, we enforce session time-out.

In two-factor authentication, logging in with credentials is not enough.  
The user needs to demonstrate that he is who claims to be by sending him an SMS message alerting him of authentication activity at the same time giving him his one-time 6 digit password and only then the user can be reauthenticated.


