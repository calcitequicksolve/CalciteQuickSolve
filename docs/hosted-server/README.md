# CalciteQuickSolve hosted server

Server and shared WUI for **1.1.1**. The service runs unattended. The WUI
opens workspaces with server sign-in and supports a separate vault password
per workspace. Native connections resume using their device-local keys.

Clients and server peers use the CQS HTTP API for two-way workspace sync.
In **Settings → Workspaces**, **Remove from server** deletes only
this server’s copy and clears its peer selections. Client and peer copies stay
intact. A client’s next sync attempt automatically adds a fresh approval request;
approval and a device-initiated first sync are required before it is restored.
Peer mirroring also needs workspace approval on the link again.

Set this instance’s display name in **Settings → General**. API discovery
reports the name and stable server ID. **Settings → API** includes listener
settings, API credentials and the client directory. The directory records
names, IDs and last-seen times; removing an entry preserves credentials and
sync history, and the client reappears on its next request.

Use the API header shown in Settings, normally `X-CQS-API-Key`, with the
generated credential as its value. A name may be reused once its active
credential is revoked. Revoked credentials remain listed for 30 days.
SQLite is the default; PostgreSQL supports deployments with network storage.
Every allowed user/group shares the tenant and admin access. Protected
workspaces use a shared vault password. The hosted WUI
is part of the paid self-hosted distribution; native licensing is unchanged.
Licensing services and PHP signing remain in Website/signing.

## Check sync activity

In a shared note, **Synced X/Y** counts the clients that confirmed this revision out of all clients syncing that workspace. On Windows and Android, it counts linked servers.

Open **Settings → Activity** to check pending and completed transfers. Expand an item in **Details** to copy a revision ID. The encrypted size excludes retries and protocol overhead. Recent entries clear on restart. The server reconstructs pending work from the current revisions and each client’s receipt. Older revision details may be unavailable after a restart.

For historical reporting, collect the server’s JSON logs. `SYNC_PUBLISHED` records a publication and `SYNC_CONFIRMED` records a client receipt. The publishing device can confirm its own upload, so use one event type for each metric. `noteCount` counts distinct notes and `byKind.note` counts revisions. Join additional `SYNC_REFERENCES` lines by `correlation_id`. Match `workspaceId` and `refs[].revisionId` across events to follow a delivery. Administrators can review server and MCP actions in **Settings → Audit**.

## Run with Docker Compose

Use the Linux amd64 image `slyke/calcitequicksolve-server:v1.1.1`. For an
upgrade, back up the current installation and keep the existing configuration,
data volume and Compose project name. Change the image tag, then run
`docker compose pull` and `docker compose up -d` in that project.

For a new server, create a private directory outside any Git checkout.

1. Download [compose.yaml](compose.yaml) into that directory and save
   [config.example.json5](config.example.json5) beside it as `config.json5`.
2. Create a verifier for the initial `owner` account. Enter the password
   on standard input and end input. Keep the password out of command arguments.

   ```sh
   docker run --rm -i slyke/calcitequicksolve-server:v1.1.1 hash-password
   ```

3. Create `server.env` beside the Compose file. Use the public address of
   this instance and replace the placeholder with the complete verifier.
   Keep the single quotes so Compose preserves any dollar signs.

   ```dotenv
   CQS_PUBLIC_BASE_URL=https://cqs.example.com
   CQS_OWNER_PASSWORD_HASH='REPLACE_WITH_VERIFIER'
   ```

4. Save the signed Notes activation as `server.activation` alongside the
   configuration. The container runs as UID and GID 1000. Make its two
   mounted files readable by that user and restrict access to the host files.
5. Run `docker compose up -d`. The example binds the HTTP listener to host
   loopback on port 8788. For remote access, forward the public HTTPS address
   through a TLS reverse proxy. Sign in as `owner` and check **Settings → License**.

The example mounts the configuration read-only, persists `/data` and drops
Linux capabilities. Apply configuration file changes on the host. For Kubernetes,
use the [secret template](kubernetes-license.yaml) and mount its `activation`
entry at `/run/secrets/cqs/activation`. Keep populated secrets out of source control.

`CQS_CONFIG` selects a JSON5 file. Relative paths resolve from its directory.
Whole values such as `'${CQS_DATABASE_URL}'` reference environment variables
recursively. Unset variables become null, empty variables stay empty, partial
substitutions are not performed, and resolved configuration is schema-validated.
Secrets are masked in settings/discovery and excluded from ordinary logs.

## NFS and PostgreSQL

Use PostgreSQL when `/data` lives on NFS. Immutable encrypted
blobs and provider files may use NFS; PostgreSQL stores metadata. The filesystem
must support durable fsync, atomic same-directory rename and hard links. Failed
persistence prevents acknowledgement. Run **one application replica per tenant
and provider tree**; PostgreSQL transactions do not coordinate multiple scanners.

SQLite uses WAL and full synchronous commits. Its database, WAL and shared-memory
files **must stay on a local filesystem**. Startup refuses detected NFS/SMB and
other known network filesystems. Alternatively, set `database.path` to an
absolute path on a separate local volume while keeping blobs on NFS. Unusual
drivers can hide a remote backend from detection; preserve this storage rule.
See [SQLite's WAL requirements](https://www.sqlite.org/wal.html).

For an external PostgreSQL database, set `CQS_DATABASE_URL` in `server.env`
to the connection URL for the application role. Replace the SQLite setting
in `config.json5` with this entry.

```json5
database: { engine: 'postgres', url: '${CQS_DATABASE_URL}', poolSize: 8 },
```

Use `database.caFile` for the mounted PostgreSQL CA file when required.
The image includes PostgreSQL 17 backup utilities. Verify backup and restore
compatibility before adopting a newer database version.

## License activation

Notes and workspace sync require a signed CQS Full/Notes activation. The same activation can
cover multiple mesh nodes. Servers and their clients can use different
activations. Mount the signed activation as a read-only file and set
`license: { file: '/run/secrets/cqs/activation' }` in the server JSON5 config.
Relative paths resolve from the config file’s directory. Whitespace is
stripped before signature verification, so the token can span several lines.
Restart the server after changing the file. **Settings → License** displays
the status, source, file path and any expiry.

Without a valid activation file, signed-in users get calculator mode.
Calculator history and settings in this mode are stored in the browser.
There is no server trial. For a previously saved activation, mount the signed
token and set `license.file` to its path.

Startup diagnostics report the license state, mode and configured path.
A `SERVER_LICENSE_WARNING` identifies an unconfigured, missing, unreadable,
empty, invalid or expired activation and explains why calculator mode is used.
Activation contents are excluded from these messages.

## Authentication and client setup

`auth.allowedUsers` and `auth.allowedGroups` are exact allowlists with **OR**
semantics. Every allowed sign-in can administer the shared tenant. Under
**Settings → API → Named API credentials**, create a workspace sync key
with both read and write access, or a key scoped to clone backups. Keys are
shown once, stored as SHA-256 verifiers, and can be revoked immediately.
**Settings → MCP** controls agent access and its optional read-only mode.
Authentication methods can be combined:

- Standard login uses configured usernames, scrypt verifiers and groups.
- Trusted-header login checks the actual socket peer against literal IPs/CIDRs
  and an optional proxy secret. The proxy must strip client identity headers and
  set its own. Forwarded client-IP headers never establish trust.
- OpenID Connect verifies issuer/audience/signatures and uses authorization code
  flow, PKCE, state and nonce. Configure separate `auth.oauth.wui` and
  `auth.oauth.native` registrations. Their callbacks are
  `/api/v1/auth/oauth/wui/callback` on the browser’s configured access URL
  and `/api/v1/auth/oauth/native/callback` on `publicBaseUrl`.

### Multiple access URLs

Set the primary HTTPS origin in `publicBaseUrl` and additional origins in
`publicAliases`, for example `['https://cqs.internal.example']`. Route each
hostname to the same service and preserve its original `Host` header at the
proxy. For WUI OAuth, register `/api/v1/auth/oauth/wui/callback` on each
hostname. Native OAuth keeps its callback on the primary URL. Browser sessions
are scoped per origin. Every configured URL serves the same server ID,
workspaces and sync API.

### Native gateway sign-in

Advertise an OAuth gateway registration through `auth.gateway` so Windows and
Android users can complete gateway and CQS sign-in with **Sign in with OAuth**.
The gateway registration is a public native client using authorization code
flow and S256 PKCE. Its loopback redirect is
`http://127.0.0.1/cqs-gateway/callback` with a dynamically allocated port.
Configure the gateway to permit that loopback redirect with any port.

```json5
auth: {
  gateway: {
    issuer: 'https://login.example.com',
    clientId: 'cqs-native-gateway',
    scopes: ['api.access'],
    audience: 'https://cqs.example.com/api/v1/',
    headerName: 'X-CQS-Gateway-Authorization',
    responseMode: 'query',
  },
},
```

Native CQS sessions persist across app and service restarts until sign-out or revocation.
The browser cookie lifetime is set by `auth.sessionHours`. For silent gateway renewal,
allow the `refresh_token` grant on the gateway's public client. For OIDC providers that
require `offline_access`, include it in both the registered scopes and `auth.gateway.scopes`.
Sign in once and save the connection to store the renewable grant on the device.

Use the registration and scopes accepted by your gateway. `audience` and
`resource` are optional. `discoveryUrl` can select an explicit HTTPS discovery
document. Otherwise the app tries the issuer's OIDC discovery URL and falls
back to OAuth authorization-server metadata when OIDC discovery returns 404.
The provider can advertise pushed authorization requests. Set `responseMode`
to `form_post` when the client registration requires that response mode.
Authelia's bearer authorization uses the `authelia.bearer.authz` scope. The
existing CQS gateway deployment also registers `form_post` and the API audience.

`GET /api/v1/auth/discovery` publishes these public registration details before
sign-in. Keep this route reachable through the proxy. NGINX or the gateway
validates the gateway token and strips its header before forwarding to CQS.
CQS then authenticates its own API credential or account session. The app
keeps these credentials bound to the selected server. A provider's discovery
document supplies endpoints and capabilities. The CQS administrator supplies
the client ID and requested access in `auth.gateway`.

### Native OAuth settings

The Windows and Android apps use the provider registration in `auth.oauth.native`.
CQS reads the issuer’s OpenID Connect discovery document for OAuth endpoints.
The server chooses the client ID, callback and default scopes. A local account
can also be offered through `auth.local`.

In **Advanced OAuth settings**, blank fields use the server configuration.
**Expected issuer** and **Expected client ID** check the configured registration.
Use the following server settings to control discovery and scopes.

- `discoveryUrl` sets the default HTTPS `/.well-known/` discovery URL. When
  omitted, CQS discovers it from `issuer`.
- `allowedDiscoveryUrls` lists additional HTTPS discovery URLs clients may
  select. Each document must declare the configured `issuer`.
- `scopes` sets the default scopes. It defaults to `openid profile email`.
  `allowedScopes` lists extra scopes a client may request. A client-supplied
  scope list must include `openid`.

`GET /api/v1/auth/discovery` advertises native login without provider secrets.
Desktop and Android open the system browser. A short-lived callback ticket is
polled with an app-held secret and PKCE verifier; tokens never enter redirect
URLs. WUI login instead binds its callback to the initiating browser and uses
HttpOnly/SameSite cookies, secure cookies on HTTPS, CSRF and origin checks.
Restart discards incomplete OAuth flows; start login again.
Allow the public OAuth callback paths through custom gateway header checks:
the system browser cannot attach headers stored in the native app. Callback
state/nonce validation and the app's PKCE-bound polling still protect sign-in.

In Desktop/Android, open Settings → Sync → Server & encrypted sync.
Add a server and set any required gateway headers. Use the X-CQS-API-Key row
for a CQS API key. Test connection checks reachability and workspace access.
The app stores headers and session credentials on each device and sends them
with requests to CQS. When a gateway forwards its own Authorization header,
set server `auth.bearerEnabled` to false. Re-login preserves bindings and edits.
The app’s **Help & Docs → Connect to a CQS server** guide covers connection
security, sign-in options, and sync controls.

The native clients listen for change notifications at `/api/v1/sync/watch`.
Reverse proxies can forward WebSocket upgrades on that path using the same
authentication headers as the HTTP API. The WebSocket signals changes. Clients
exchange encrypted workspace data over HTTP. If WebSocket is unavailable,
clients wait their configured interval after each sync before polling again.

In **Settings → Sync**, open **Workspaces** on the client connection. Check
local or server workspaces, then choose **Save server** or **Save settings**.
**Save server** closes the editor. **Discard changes** asks for confirmation
if you edited the connection or selected workspaces.
Use **Cancel request** to withdraw this device’s request. Once linked, you can
pause a single workspace while other workspaces continue syncing. Workspace
details list the servers using that workspace.

On the server, open **Settings → Sync → Workspace approvals**. Approve or
reject a request on its row. **Request details** shows device IDs and names.
You can also preapprove a workspace ID. The result appears under the button.
After rejection, choose **Retry workspace request** on the client. Approval
leaves the server **Awaiting first sync**. On the requesting device, choose
**Review workspace sync** or open **Settings → Sync**. Choose **Start first sync**
under **First sync** for each approved workspace on that device. After upload,
activate the new workspace in the WUI to include its notes in the current view.

Ordinary workspaces use server sign-in for first sync. Native clients replicate
vault-protected notes, history and attachments as encrypted records. Reading
them requires the matching keys in an unlocked native vault. Transfer those
keys to new devices using the existing key-sharing tools. An additional note
or workspace password is required again after a vault lock. Existing copies
and previously published versions of a plain note can remain readable after
you enable encryption. A locked server can observe record sizes and timing.

For folder transport, share the native workspace's `cqs-sync-v1` directory and mount
that directory at `sync.folder`. Never synchronize the live database, profile,
device credentials or local recovery directory. The transport is encrypted;
existing raw workspace files follow their existing local protection policy, so
sharing the whole raw folder can expose plain notes.
Existing optional native note-level keys still use native Security import/export;
they are not personal signing-key material to distribute automatically with a
connection. Native import waits safely if an existing protection key is missing.

## Link servers

1. On the receiving server, open **Settings → Sync → Server peers** and create
   a pairing code.
2. On the initiating server, enter the receiver’s HTTPS URL and pairing code.
   Open **Custom request headers** for gateway or CQS API credentials, or
   **OAuth sign-in** to authorize pairing with the receiver’s native OAuth
   registration. Select the workspaces you want to mirror.
3. On the receiver, accept each offered workspace ID on that link. Either side
   can offer additional workspaces later. A workspace can use multiple links.

The initiating server pulls and pushes over one link. Each node knows its
direct peers. Peers preserve signed operation IDs, so changes returning
through a cycle are applied once. Peers resume from saved cursors after a
disconnect. Concurrent note revisions use the same merge and review as
client sync.

Set `peers.requireAuthenticatedPairing: true` on a receiver to require a
CQS sign-in or a read/write API credential with the pairing code. OAuth is
used during pairing. The peer credential takes over for background sync,
and custom gateway headers stay on the outgoing link. Replace them from that
link’s **Connection headers** section when a gateway credential changes.

To let a peer’s WUI open a sign-in-only workspace, explicitly share server
sign-in access with that peer. Rotate keys at the workspace’s originating
server. Synchronize all replicas and pause edits and mirroring
before rotating. Allow the new key epoch to propagate before resuming edits
on the replicas.

## Saved calculations and workspace sync

New calculations and graphs use the default save workspace. Open **History**,
select the tag icon beside the star, then choose the destination under
**Calculation details → Workspace**. **Move** keeps the calculation ID.
**Copy** creates an independent record with a new ID. A protected destination
must be unlocked. Moving to an ordinary workspace stores the record in the clear
on the native device. Existing exports, earlier revisions and backups can remain.

On Windows and Android, use **Settings → Sync → Edit** on the saved server
and select **Sync saved calculations and graphs** under each linked workspace.
Variables and functions have their own single workspace selection.
Keep clients on 1.1.0 or later for workspace-aware calculation sync.
Folder synchronization alone does not transfer saved calculations.

A server can store and relay protected notes and attachments without holding
the workspace key. Choose **Separate vault password** and leave access via
server sign-in disabled for that workspace. An explicitly authorized MCP
content agent can return readable content while unlocked.

## Active workspaces and vault keys

Open **Workspaces** and activate the workspaces whose notes you want to see
together. Choose **Default save workspace** for new notes and calculations. Each note keeps its
workspace, history and attachments. The WUI remembers the active selection
across reloads. Deactivating a workspace hides its notes from the combined
view. Open workspaces can continue syncing in that tab until locked or closed.
Use /calc, /notes, /settings, /settings/api, /settings/mcp, or /settings/license
to link directly to those views. Browser QR import accepts individual CQS
note transfers through the camera or QR images. Use a transfer password for
encrypted QR imports in the browser.

The WUI encrypts IndexedDB and draft recovery per workspace. Unlocked vaults
can resume on reload in the same tab while the browser sign-in is valid. The
tab keeps encrypted unlock keys and the session supplies the wrapping key.
Manual lock and 15 minutes of inactivity close protected vaults. Workspaces
that use server sign-in stay open. Signing out closes all workspaces. Protected
names appear in the picker after the first unlock in a browser.

New workspaces default to **Server sign-in only**. Select **Separate vault
password** to require an additional password. During an existing vault unlock,
**Use server sign-in for future access to this workspace** changes its access.
Authorized WUI users and native clients with read/write sync access can then
open ordinary content. Protect sync API keys accordingly. This mode
stores the workspace key in the server database and its backups, where an
administrator or backup holder can use it to decrypt workspace data. Syncthing
transport contains only the regular encrypted workspace records. Setting a new
vault password with key rotation ends server sign-in access for the new epoch.

After initial setup, the app shell, calculator worker and history WASM can work
offline. Use a vault password or saved recovery key to open an offline workspace
after reload. Save the optional recovery key for a new server sign-in workspace
if you also use it offline. The service worker caches
the app shell and its assets. Browser storage can be evicted.

Notes retain immutable revision DAGs and attachment dependencies. The shared
Rust engine merges compatible offline edits and retains overlaps for the same
Basic/Advanced review as native apps. Resolutions record reviewed parents and
propagate. Calculator history merges by immutable UUID. Competing definitions,
graphs and workspace-name edits require review. Whole device settings and
license/transport secrets are not synchronized.

Vault-key controls rotate future encryption to a new shared password/recovery
key. Signed, journaled epoch transitions keep old history keys inside the new
encrypted bundle while preserving opaque logical IDs. Save the new recovery key
separately. Other clients retain old-epoch offline edits, unlock the updated
vault and re-encrypt pending publications before resuming. Rotation cannot erase
previously downloaded content. Remove revoked accounts/groups/API credentials
separately: owner-level authorization permits enrolling a device again. Native
sessions are bound to their device and are denied when it is revoked.

Opaque IDs, sizes, timing, device IDs and graph topology remain visible. An
actively malicious web host could replace newly delivered JavaScript and attack
an unlocked browser key. Independently trusted native releases offer a stronger
boundary. CSP prohibits third-party scripts and permits WASM compilation for
the shared history engine.

## Backup and restore

The Web UI groups these operations under **Settings → API → Server backups**.
Archives are prepared on the current server and downloaded for recovery or
migration. The optional previous backup reference is the completed backup ID
that the API calls a cursor. Use **Server peers** for ongoing workspace sync.

Use a dedicated `backup:clone` key. `POST /api/v1/admin/clone` prepares a job;
`GET /api/v1/admin/clone/{id}` reports status and its completed cursor;
`GET /api/v1/admin/clone/{id}/archive` downloads resumable NDJSON. A convenience
`GET /api/v1/admin/clone` prepares and streams a full clone. Supply the last
completed cursor as `since` for an increment. Every increment has a complete
native database snapshot and only additional required blobs. Expired/foreign
cursors require a full clone. Advance a backup cursor only after verifying the
final completion record and checksums.

SQLite uses its online backup API. PostgreSQL exports one consistent snapshot
for the dump and inventory. Archives retain encrypted history, wrapped keys,
server sign-in keys, metadata and authentication verifiers. Uncommitted staging
is excluded.
**Archive encryption belongs to the caller**, without another CQS backup password
layer. Protect and retain JSON5/env inputs, TLS keys/certificates and database
role setup separately. Workspace passwords/recovery keys remain with clients.

Restore offline into an **empty** data directory and, for PostgreSQL, an empty
dedicated target database:

```sh
CQS_CONFIG=/etc/cqs/restore.json5 calcitequicksolve-server restore full.jsonl increment-1.jsonl
```

The restore config supplies the destination and backend. Restore verifies
streams, chunks, manifests, native dumps, generation and blob closure. Existing
data and truncated chains are rejected. It starts a new server generation,
revokes sessions/server-created API keys and invalidates clone cursors.
Configuration-defined credentials remain external. Clients reconcile retained
local history and repair lost acknowledged objects from their encrypted journal.
Take a fresh full clone after key rotation. A restore advertising an older key
epoch deliberately pauses clients; use a clone matching the newer epoch or an
authorized recovery of retained data before resuming. It never silently replaces
a client's newer keys. Start a fresh full backup after restore. Regularly test
restore; copying a running
SQLite database directory is not a backup.

## MCP and operations

Enable `/mcp` with `mcp.enabled`. The official SDK provides Streamable HTTP and
scoped tools reuse the domain services. Read-only mode hides content write tools.
Content tools need an explicitly granted unlocked client; otherwise they report
`NO_CONTENT_AGENT` or `WORKSPACE_LOCKED`. A grant permits requested plaintext to
pass through the server to authorized callers while keys stay in the app.
Writes default to dry-run and require expected history heads. Audit stores known
operation names, workspace IDs and hashed principals, never tool arguments,
credentials or note text, retaining at most 1,000 entries. Administrators can
read `/api/v1/admin/audit`.

`/livez` checks the process. `/readyz` checks database, blob/provider access and
required WUI assets. Probes report version/build hash without tenant details.
Logs/errors use `correlation_id` and stable codes without recording request
bodies, auth headers or exception dumps. WUI settings provide listener, TLS,
path and database checks. Listener changes validate before a confirmed restart
and roll back the original configuration on failed startup. Database/data-root
changes require offline migration. Apply proxy limits as well as app limits.

## Check the installation

Run `curl -fsS http://127.0.0.1:8788/readyz` from the host. Check
`/api/v1/meta` for the server version and identity. The [API reference](openapi.json)
also ships at `/api/v1/openapi.json`. Follow [Connect to a CQS server](../server-connections.md)
to approve the first workspace, then confirm the sync status on both devices.
