The Trustmark Realm comes with five pre-defined clients:
* tpat
* tat
* tbr
* trpt
* userinfo

Each of these existing clients needs to be edited or removed and replaced with clients that match the trustmark tools you are deploying.  The names (client IDs) of each must match the client ID specified in the config file of the respective tool.  

Additionally, the ``Valid redirect URIs`` field must be set for each tool.  If it does not match what the individual tool is expecting, Keycloak will put up an error indicating the redirect_uri is invalid when a user tries to login.  Typically this URL will follow a pattern like this:

> [BASE URL of Trustmark  Tools] / [tool identifier] / *login/oauth2/code/keycloak*

Some examples of this for the NIEF tools, which are hosted on the domain https://trustmark.nief.org:
* https://trustmark.nief.org/tat/login/oauth2/code/keycloak
* https://trustmark.nief.org/tbr/login/oauth2/code/keycloak
* https://trustmark.nief.org/tpat/login/oauth2/code/keycloak
* https://trustmark.nief.org/trpt/login/oauth2/code/keycloak

