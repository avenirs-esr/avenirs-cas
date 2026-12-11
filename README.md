# avenirs-cas

CAS server of Avenirs-ESR ePortfolio: the [Apereo CAS](https://apereo.github.io/cas/) overlay
(CAS 8.0, Java 25) with the FER/WAYF extensions of `src/` (SAML federation, see
[README-SAML.md](README-SAML.md)).

The CI publishes the image `ghcr.io/avenirs-esr/avenirs-cas` (`develop`, git tags, `sha-<commit>`;
linux/amd64 and linux/arm64). [srv-dev](https://github.com/avenirs-esr/srv-dev) runs it
(`services/cas/docker-compose.yml`): this repository holds the code, srv-dev the deployment.

## Configuration

Nothing is specific to a server in the image: `etc/cas/config/cas.properties` reads its values
from environment variables, set by srv-dev.

| Variable | Use |
| --- | --- |
| `AVENIRS_CAS_SERVER_NAME` | Public URL of CAS (`https://localhost` on a developer machine) |
| `SEC_CAS_*` | Crypto keys (TGC, webflow, OIDC) |
| `SEC_POSTGRES_PASSWORD` | Database of the CAS users |
| `SEC_APISIX_OIDC_CLIENT_ID`, `SEC_APISIX_OIDC_CLIENT_SECRET` | OIDC client of the gateway, written into `etc/cas/services/apim-4000.json` at startup by `entrypoint.sh` (CAS does not resolve variables in service definitions) |
| `AVENIRS_CAS_FER_*` | FER federation endpoints |

## Build locally

```bash
docker build -t ghcr.io/avenirs-esr/avenirs-cas:local .
```

Then, in srv-dev, `AVENIRS_CAS_IMAGE_TAG=local` in `.env` runs this image.

## Upgrade CAS

The overlay files (`build.gradle`, `gradle/`, `gradlew`, `settings.gradle`, `gradle.properties`)
come from [cas-overlay-template](https://github.com/apereo/cas-overlay-template), branch of the CAS
version in `gradle.properties`. Compare them with the new branch, then build and run the image in
srv-dev before opening the pull request.
