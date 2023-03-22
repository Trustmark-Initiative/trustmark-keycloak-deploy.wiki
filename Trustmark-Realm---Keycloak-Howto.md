Keycloak is a very rich user identity management platform, and it's full capabilities are far beyond the scope of the small number of use cases documented here.  If you want to learn more about Keycloak, the best source is their formal documentation: https://www.keycloak.org

The current deployer automatically uses the latest version of Keycloak.  If you are doing complicated and extensive customization, you may wish to fix the version of Keycloak used by changing ``latest`` to a specific release in the ``docker-compose.yml``:

>      image: "quay.io/keycloak/keycloak:latest"

