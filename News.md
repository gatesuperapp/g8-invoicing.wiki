_27/02/2023_
We have a new website, in French first for our first users! 
https://the-gate.app/
We use Stripe to handle subscriptions

@yazaroual added the "refresh token" & other auth endpoints to the API

_16/02/2024_
The app & the backend are connected!👯 
On the Android app, the user can sign up on a "My account" page. He is immediately signed in after. 
Next step: redesign the flow + use interceptor & a refresh token 

_14/02/2024_

@yazaroual created a first version of the API with Ktor, with authentication and authorization using a JWT and already deployed it on Digital Ocean (& on a UE server obviously)! Many thanks for this work 🔥 
https://g8-api-4zjqp.ondigitalocean.app/swagger

Next steps:
- create the login/sign up system in the Android app to get users subscription status (which is fake for now)
- create the G8 website (with Ktor, because Kotlin is our bff) with authentication and (real) option to subscribe
