# Grav on TOS privacy policy

The NAS administrator operates this site and controls accounts, installed themes and plugins, logging, and backups.

## Processing and storage

Grav stores pages, user account details and password hashes, media, and configuration in files on the `/config` Docker volume. The installed admin plugin uses browser sessions. Docker and web-server logs may include addresses, timestamps, request paths and errors. Site operators decide which pages and media are available to visitors.

## Sharing and external services

The administration interface and Grav package manager can contact the Grav package index and upstream package distribution servers for update checks, themes and plugins. A configured theme or page can cause a visitor's browser to contact the origins of embedded content. Enabled plugins and forms can collect submissions or send email according to their configuration. TOS installation and updates can contact the TOS platform, GitHub Releases and the LinuxServer image registry.

## Retention and data requests

Administrators may edit or remove locally stored page, account and media files through the app's administration interface or the host's volume-management tools. The NAS administrator handles access, correction and deletion requests and is responsible for logs and retained backups. Review the TOS volume-removal options before uninstalling.

Restrict first-run setup and use TLS for administrator access over networks. Send packaging issues to the repository issue tracker without including credentials or private pages.
