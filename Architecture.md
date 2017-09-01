Overview of the system's technical architecture.

1. [Technologies](#technologies)

2. [Database structure](#database-structure)

3. [Class structure](#class-structure)

4. [Authentication](#authentication)

# Technologies

The app is built with [Rails 5.1.1](http://weblog.rubyonrails.org/2017/4/27/Rails-5-1-final/) backend and [React](https://facebook.github.io/react/) frontend.

The backend is built like an API, and all interaction from the React-frontend with the Rails backend are handled with http-request using the javascript [fetch-library](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API). 

Data is requested mostly in whole tables (i.e. all publications, all categories), and collected on page refresh. 

All backend interactions are handled by the DatabaseConnection class and all other classes that need to make requests to the backend just call DatabaseConnector's static methods. 

All queries need to have a header with a csrf-token because the Rails backend is protected against forgery. 

Additionally, queries that require authentication are performed with the header title 'Authorization' and the user's auth_token value.

# Database structure

![Database structure](https://github.com/Mahtis/fysio2/blob/master/docs/diagrams/database_diagram.png "Application's database structure")

# Class structure
![Class structure](https://github.com/Mahtis/fysio2/blob/master/docs/diagrams/class_diagram.png "Application's class structure")

# Authentication
The authentication is handled entirely on the server side. The application has OAuth2 authentication via Github and also a traditional server-side username-password authentication.

## Server side authentication
On the backend, the application uses the [Omniauth-github gem](https://github.com/intridea/omniauth-github) for the OAuth authentication. For now there is only authentication via Github, but adding Facebook or other source is simple. Just install the specific gem and add it as a provider to the config/initializers/omniauth.rb file. The application needs to also be registered with the authentication provider (e.g. Github), where you specify your application request and callback addresses, and where you also receive a key and a secret code for your application that need to be passed on when making the authentication request. These key and secret codes need to be added to Rails, preferably as environment variables.

The application's own authentication system uses the built-in rails functionality and hashes the passwords with [bcrypt-gem](https://github.com/codahale/bcrypt-ruby). Note that passwords are stored only in their hashed form so the original password cannot be restored later on.

The authentication process proceeds so that if the authentication is done via Oauth, the username is extracted from the response and is searched from the database. If the user is found, a json web token (jwt) is encoded from the username, expiration time (24 hours by default) and the application's secret key. This token is then stored into a 'auth_token' cookie. The token needs to attached to all requests that require authorization. If the the authentication is done via the application's own system, the backend searches for the user in the database and when it finds, compares the hashed version of the password to the one in the database. Again, if the authentication is successful, the 'auth_token' cookie is saved, and also the json representation of the user.

## Client side authentication 
For the Oauth authentication, only a link to 'auth/github' is needed to start the github authentication. 

In general, on the client side the authentication is purely based on passing the auth_token in the request headers under 'Authorization'. The backend decodes this token and if it's a valid token and user, allows access.

## Related files
App.js (check if a user is currenlty signed in)

Login.js (handle log-ins)

DatabaseConnector.js (handles actual fetch requests for current user, and logging in)

application_controller.rb (define how requests are authenticated)

authentication_controller.rb (defines logging in authentication, github authentication and getting current user)

authenticate_user.rb (handles user log-ins)

authenticate_api_request.rb (handles authenticating api requests)

json_web_token.rb (defines how jwt's are encoded and decoded)

omniauth.rb (contains list of OAuth providers)

## More info
[jwt gem](https://github.com/jwt/ruby-jwt)

[jwt tutorial](https://nebulab.it/blog/authentication-with-rails-jwt-and-react/)

[jwt tutorial 2](https://www.pluralsight.com/guides/ruby-ruby-on-rails/token-based-authentication-with-ruby-on-rails-5-api)

[jwt tutorial 3](https://vladimirponomarev.com/blog/authentication-in-react-apps-jwt)

[Github OAuth page](https://developer.github.com/apps/building-integrations/setting-up-and-registering-oauth-apps/about-authorization-options-for-oauth-apps/)

[Omniauth github page](https://github.com/omniauth/omniauth)