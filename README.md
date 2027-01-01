# PROPer Tracking for Home Assistant OS

Public installation metadata only. Both container images require private registry access. Please do not post configuration, logs or support data here.

## Installation

1. Add https://github.com/airxcelltd/proper-haos to the Home Assistant app store. Configure private ghcr.io access in Supervisor before installing.
2. Install both apps. Configure three distinct PostgreSQL passwords of at least 16 characters. Start PostgreSQL first.
3. Match the application and migration passwords in the application. Keep the supplied internal database hostname for this repository URL. Set origin to the private Tailscale HTTPS service URL without a trailing slash.
4. Before first start, configure the administrator email and a new test password of at least 14 characters. For migration, provide the encrypted snapshot through the private app config directory and its key through settings. Omitting both creates an empty system.
5. Start PROPer Tracking. Route the authorised private service to http://e0123f46-application:8080 internally. Verify login and data, then clear the temporary password and import key and remove the transferred snapshot.

Use a coordinated backup of both apps before installing updates. Test environment only.
