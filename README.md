# FileGator for TerraMaster TOS

FileGator is a multi-user web file manager. These are offline TerraMaster packaging materials; no TerraMaster submission has been made.

- Upstream: https://github.com/filegator/filegator
- Docker image: `filegator/filegator:v7.16.9-multiarch`
- License: MIT
- Architectures: `linux/amd64`, `linux/arm64`
- App IDs: `filegator-extra-tnas`, `filegator-extra-tnas-arm64`
- Container port: `8080`; example host port: `35569`
- Persistent paths: `./repository:/var/www/filegator/repository`, `./private:/var/www/filegator/private`
- ARM64 runtime evidence: `publish/extra100-filegator-runtime-arm64-20261204-fixed2.json`

Change the upstream default administrator password during first setup. No credentials are stored here.
