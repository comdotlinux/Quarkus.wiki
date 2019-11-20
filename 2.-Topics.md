### This is what we will cover!
* [Microprofile Config](https://microprofile.io/project/eclipse/microprofile-config) with [Quarkus](https://quarkus.io/guides/config)
    * Injection
    * Profiles
    * Sources / Vault
    * example generation / searching
* [Microprofile Metrics](https://github.com/eclipse/microprofile-metrics/blob/master/spec/src/main/asciidoc/app-programming-model.adoc#app-programming-model) with [Quarkus](https://quarkus.io/guides/microprofile-metrics)
* [Health Checks](https://microprofile.io/project/eclipse/microprofile-health) with [Quarkus](https://quarkus.io/guides/microprofile-health)
* [OpenAPI](https://microprofile.io/project/eclipse/microprofile-open-api) / [Swagger UI](https://swagger.io/tools/swagger-ui/) with [Quarkus](https://quarkus.io/guides/openapi-swaggerui)
* [Microprofile Fault Tolerance](https://microprofile.io/project/eclipse/microprofile-fault-tolerance) with [Quarkus](https://quarkus.io/guides/microprofile-fault-tolerance)
* [Native Images](https://www.graalvm.org/docs/reference-manual/native-image/) with [Quarkus](https://quarkus.io/guides/building-native-image) and [Some Tips](https://quarkus.io/guides/writing-native-applications-tips) and [Quarkus native images with SSL](https://quarkus.io/guides/native-and-ssl)
    * `oc new-build --binary --name=quarkus -l app=quarkus`
    * `oc patch bc/quarkus -p "{\"spec\":{\"strategy\":{\"dockerStrategy\":{\"dockerfilePath\":\"src/main/docker/Dockerfile.native\"}}}}"`
    * `oc start-build quarkus --from-dir=. --follow`
    * `oc new-app --image-stream=quarkus:latest`
    * `oc expose service quarkus`
    * `export URL="http://$(oc get route | grep quarkus | awk '{print $2}')"`
    * `echo "Application URL: $URL"`
    * `curl $URL/endpoint_here && echo`
* [Authorization](https://quarkus.io/guides/security-keycloak-authorization) using [Keycloak](https://www.keycloak.org/)
* [Quarkus Panache](https://quarkus.io/guides/hibernate-orm-panache) -- Depending upon time