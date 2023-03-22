Keycloak is a very rich user identity management platform, and it's full capabilities are far beyond the scope of the small number of use cases documented here.  If you want to learn more about Keycloak, the best source is their formal documentation: https://www.keycloak.org

The current deployer automatically uses the latest version of Keycloak.  If you are doing complicated and extensive customization, you may wish to fix the version of Keycloak used by changing ``latest`` to a specific release in the ``docker-compose.yml``:

      image: "quay.io/keycloak/keycloak:latest"

The following are the most important use cases for Trustmark Tools Admins when using Keycloak:

* [[Enabling SSO from your enterprise]]
* [[Adding new clients for protected APIs]]
* [[Granting roles/permissions to users to access the tools]]
* [[Configuring clients for SSO]]

> **TIP**: Whenever you are using the Keycloak administrator UI, you almost always only care about making changes to the ``Trustmark`` Realm and not the ``Master`` Realm, so always be mindful of the realm you are in when making changes.

