Describing every way SSO can be enabled into Keycloak is impractical, so this guide will just cover it at a very high level.  We have experimented with quite a few of the methods so if you need/want help, please reach out to help@trustmarkinitiative.org.

Quick Steps:
* Be in the trustmark realm.
* Click ``Identity Providers`` on the left menu
* Click the type of Identity Provider from the numerous listed.
* Configure as appropriate for the type of provider

A few notes on configuring SAML IDPs, specifically ones that adhere to NIEF attributes:
* The ``Alias`` cannot be changed after you save the IDP and it's part of URLs, you should set it to something like 'org-idp' or something meaningful to you, but that can show up in a URL without creating escaping issues.
* The ``Display name`` should be descriptive in a way that your users will understand, such as "Login from Our Organization IDP" as this is the text that will show up on the landing page they will see each time they login to the Trustmark Tools.
* For NIEF conforming IDPs (or any IDP that uses transient name identifiers), you will need to turn off the ``Use entity descriptor`` toggle, upload the metadata for the IDP, and then configure it to map to an appropriate NIEF attribute.  EmailAddressText or UniqueId are good options for that.

