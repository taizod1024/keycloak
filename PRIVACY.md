# Privacy and Data Handling

Last updated: 2026-12-15

This statement applies to the Keycloak server distribution packaged for Windows in this repository. Keycloak is self-hosted software, not a service operated by this repository's maintainer. The organization or person that installs and operates a Keycloak server controls its configuration and is responsible for its use and for responding to requests about data handled by that server.

## Data handled by a Keycloak deployment

Depending on the deployment's features and configuration, Keycloak can process and persist personal and sensitive identity data, including:

- Account and profile information, such as usernames, names, email addresses, and other attributes entered by users or administrators.
- Authentication data, including password verifiers, multifactor authentication configuration and secrets, recovery codes, and credentials managed through configured identity providers.
- Session and authentication state, access and refresh tokens, and related authorization data.
- User, realm, client, role, group, federation, and identity-provider configuration.
- Events and logs that may contain account identifiers, network information, or other request details, depending on configuration.

Keycloak uses this information to provide identity, authentication, authorization, account administration, and any integrations enabled by the operator.

## Storage, transmission, and other services

Keycloak stores data in the database configured by the operator. Its development-mode default database stores data locally in the installation's `data` directory; this default is intended for development and evaluation, not production. Production operators choose and manage their database, backups, log destinations, and any other storage.

Data may be transmitted to users' browsers and applications and to external services configured by the operator, such as identity providers, LDAP directories, email/SMTP services, reverse proxies, and logging or monitoring systems. The Windows packaging in this repository does not add analytics, telemetry, or a hosted data-collection service. The package installer downloads the official Keycloak archive from GitHub when installation is initiated; GitHub may receive ordinary connection information for that download. The Microsoft OpenJDK dependency and Windows Package Manager are separate products and are governed by their respective providers' privacy information.

## Retention and deletion

There is no single retention period for all Keycloak deployments. Retention depends on the operator's database, Keycloak configuration and enabled features, log and backup policies, and external services. Operators should set appropriate session and event retention, remove accounts and other records when no longer needed, and manage deletion in databases, replicas, backups, logs, and connected services.

Upgrading this Windows package preserves existing files in its `conf`, `data`, `providers`, and `themes` directories. Uninstalling the package removes its installation directory, including data stored there (such as the local development database). Uninstalling does not remove data in an external database or copies held in separately managed backups, logs, or connected services. Back up any data that must be retained before uninstalling.

## Operator responsibilities

The operator determines what information is collected, the purposes and legal basis for processing, who can access it, where it is stored, and how long it is retained. Operators are responsible for providing notices to their users, handling applicable privacy-rights requests, securing the deployment and its integrations, and meeting applicable legal requirements. The package maintainer does not receive access to data in a Keycloak deployment and cannot retrieve, correct, or delete that data on the operator's behalf.

For production deployment guidance, see the [Keycloak production configuration guide](https://www.keycloak.org/server/configuration-production) and [database configuration guide](https://www.keycloak.org/server/db).
