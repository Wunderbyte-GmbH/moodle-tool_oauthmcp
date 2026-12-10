# Changes

## 1.1.2 (2026120300)

- Bugfix: the privacy metadata no longer names a subsystem `core_event`, which Moodle
  does not have. The compliance test of the Privacy API failed on it; the plugin's own
  tables were and are declared in full (Wunderbyte-GmbH/Wunderbyte-GmbH#2823).
- `version.php` names the supported Moodle versions (4.5 to 5.3). A CI workflow runs the
  plugin checks and the tests on these versions with PostgreSQL, MariaDB and MySQL.
- Bugfix: the connectivity check reported failures on healthy sites. It asked the MCP
  endpoint with a GET, which the endpoint answers with 405 before it challenges, and on
  a site with a private or local address Moodle's cURL blocklist refused its requests
  (HTTP 0). It now asks with a POST without a token and reaches the site's own address,
  as the self-test of the server setup page does (Wunderbyte-GmbH/Wunderbyte-GmbH#2823).
- The connectivity check shows its note on the rewrite rules only while one of the two
  webroot aliases does not answer, no longer below a list of passed checks.
- The package carries the GPL v3 licence file. Coding style and docblocks follow the
  rules the CI checks; no other change in behaviour.

## 1.1.1 (2026091800)

- Bugfix: the four cache definitions in `db/caches.php` (`sessions`, `toollist`,
  `ratelimit`, `oauthtokens`) had no `cachedef_*` language strings and showed up as
  `[[cachedef_...]]` on the cache configuration page. Added to both shipped language
  packs (Wunderbyte-GmbH/Wunderbyte-GmbH#2432).

## 1.1.0 (2026081200)

- New admin page "Automatic server setup (.htaccess)": on hosting where Moodle
  is served at the domain root and its folder is writable (and the webserver
  is not nginx), the plugin writes the two `/.well-known` discovery rewrites
  and the pass-through of the `Authorization` header into a marker-delimited
  block of the site's `.htaccess`. Site administrators only, with a preview
  and a confirm step. The previous state is kept in the plugin configuration
  and as a backup file, the write is atomic, and a live self-test restores the
  previous state when anything fails. The same page takes the change back.
- Web service tokens are accepted in the fallback header `X-Moodle-Token`, for
  hosting that strips the `Authorization` header. OAuth access tokens are not:
  they belong in the `Authorization` header. A present `Authorization` header
  always wins.
- Fix: two strings of the server setup page were missing.

## 1.0.2 (2026081100)

- Fix: OAuth redirects were broken by Moodle's `arg_separator.output`
  (`&amp;`): clients received `?code=X&amp;state=Y`, failed their state check
  and abandoned the flow. The plugin passes `&` explicitly and resets the
  separator whenever the vendored library is loaded.

## 1.0.1 (2026071001)

- The MCP session id is passed to tool sources, so a source can keep state per
  session (two clients on the same token no longer share one confirmation).
- The functions of the plugin's own external service "MCP server
  (tool_oauthmcp)" are the exposed tools; the separate service picker is gone.
  The upgrade moves the functions of previously selected services into that
  service, so nothing stops being exposed.

## 1.0.1 (2026070806)

Initial public release. A Moodle admin tool that turns the site into a remote
MCP (Model Context Protocol) server with a built-in OAuth 2.1 authorization
server:

- MCP streamable-HTTP transport (JSON-RPC 2.0, protocol versions 2025-03-26
  and 2025-06-18) with per-session handling, Origin validation and HTTPS
  enforcement.
- Two authentication modes: Moodle web service tokens and the built-in
  OAuth 2.1 server (authorization-code grant, mandatory PKCE S256,
  refresh-token rotation with reuse detection, opaque hash-stored access
  tokens, RFC 8707 resource binding, RFC 7591 dynamic client registration,
  RFC 7009 revocation, RFC 8414 / RFC 9728 discovery).
- Consent screen on top of the normal Moodle login, self-service "Connected
  MCP apps" profile page, and admin client management.
- Tool sources: external functions of selected web service definitions plus
  tools contributed by other plugins through the collect_tool_providers hook,
  with per-tool governance and mcp:read / mcp:write scopes.
- Rate limiting, audit events (token issue/refuse/revoke, consent, client
  registration, failed authentication, tool calls), a GDPR privacy provider
  and a scheduled purge task.
