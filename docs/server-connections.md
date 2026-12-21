# Connect to a CQS server

On Windows and Android, open **Settings → Sync → Server & encrypted
sync**. Choose **Add server connection** and enter a **Connection name** and
**Server URL**. Select one or more **Workspaces to synchronize** while adding the
server. Saving tests the connection and requests approval for those workspaces.
Use **Edit** beside a saved server to open its settings. **Save server** saves
the connection on this device and closes the editor. **Discard changes** asks
for confirmation if you have unsaved changes.

**Test connection** checks the URL and credentials and loads the server’s
workspace list. Turn off
**Enable server** to pause sync while keeping the settings and workspace links.
You can still test a disabled server manually. **Remove server** deletes the
saved connection and its workspace links from this device.

The connection test shows the server’s name, ID and version. Set the client name
under **Settings → General** on Windows or Android, and the server name under
**Settings → General** in the WUI. **Clients seen by this server** lists names,
IDs and last-seen times. Remove a row to hide it until the client is seen again.

## Connection security

The **Credential name** in the WUI is a label. Use the configured API header
name (by default `X-CQS-API-Key`) and paste the generated credential as its value.
An active credential reserves its name. Revoked credentials stop working
immediately, allow their names to be reused and leave the table after 30 days.
Creating or revoking a credential takes effect immediately. The table shows
when the server generated a key and the latest authenticated use it recorded.
OAuth opens in the system browser. Use **Cancel sign-in** in the client if you
close the browser page. The editor remains usable during the wait.

- **Allow HTTP on a trusted network** permits a plain HTTP connection to this server.
- **Trusted CA certificate (PEM)** adds a certificate authority while retaining
  hostname and certificate checks. Paste a PEM certificate or bundle, or choose
  **Load CA file**.
- **Allow unverified HTTPS certificates** skips certificate validation for this
  connection. Choose either a trusted CA or unverified HTTPS.

## Request headers

A new connection starts with an empty `X-CQS-API-Key` row. Enter a key if your
setup requires one, or edit or remove the row. Use **Add header** for any
firewall or reverse proxy headers. **Hide value** controls whether a value is
masked in the editor. It still sends the same value.

The app saves headers and sessions separately on each device. It sends
configured headers with requests to CQS, including sign-in, OAuth polling,
uploads and downloads. The system browser handles its own OAuth requests.

## Sign in

If your server requires a login, choose either **Sign in with OAuth** or
**Local account sign-in**, depending on which methods it supports. Skip both
if your request headers already grant access.

**Sign in with OAuth** uses CQS auth discovery and opens the system browser.
It completes the gateway sign-in advertised by the server before signing in
to CQS. The administrator supplies the gateway registration once on the server.
The app discovers the provider's OAuth endpoints and reuses a valid saved
gateway token or CQS session when available.
Return to the app afterward and choose **Save server** or **Save settings** to
keep the session. The app checks the session after sign-in and when you reopen
the server editor. Native CQS sessions persist until sign-out or revocation.
A gateway that issues refresh tokens can renew access silently, including after an app restart.
A previously saved access-only token needs a fresh sign-in when it expires.
Signing in again keeps workspace links and pending edits.

**Test connection** checks access to the sync API. A gateway that requires a
browser cookie can redirect this test even after CQS sign-in succeeds.

Each saved server also shows a compact connection status when **Sync**
opens and after connection changes are saved. Hover over an error status or
press and hold it on a touchscreen to read its tooltip.

**Advanced gateway OAuth settings** overrides the gateway registration advertised
by this server. Leave its fields blank for normal sign-in. OAuth gateways use
their configured scopes, audience or resource, and authorization header. The
provider can advertise OIDC or OAuth authorization-server metadata, and pushed
authorization requests are used when supported. Query and Form POST callbacks
are supported. When a token expires, choose **Sign in with OAuth** to reconnect.
Other gateway credentials can be entered under **Request headers**.

**Advanced OAuth settings** is collapsed below the OAuth button. Leave its
fields blank to use the provider registration and scopes configured on CQS.
CQS reads the configured issuer’s `/.well-known/openid-configuration` document
to find the sign-in endpoints. Each override is optional and saved per connection.

- **Well-known discovery URL** selects an HTTPS discovery document approved
  by the CQS administrator.
- **Expected issuer** and **Expected client ID** check that the server uses
  the intended provider registration.
- **Scopes (space-separated)** sets the scopes to request for this sign-in.
  Include `openid` and use scopes the CQS server allows.

Manual overrides require a CQS server that supports them. The server
administrator configures the provider and approved overrides in
`auth.oauth.native`.

**Local account sign-in** is the last sign-in section and starts collapsed.
Open it to enter a username and password created on this CQS server, such as
the `owner` account in the Docker example. This option is only needed if
you’re signing in with a local account.

## Synchronization

Linked workspaces exchange encrypted data over the HTTP API. WebSocket
notifications tell clients when to check for changes.
**HTTP fallback interval (seconds)** sets the delay when WebSocket
notifications are unavailable. The default is 30 seconds, with a range of 1
to 3,600 seconds. The next delay starts when the current sync finishes,
keeping one sync pass in flight. A failed API sync pauses that server until you
test it successfully or resolve a vault key change.

For an existing Windows or Android connection, choose **Workspaces** beside the
saved server. Select local or server workspaces under **Workspaces to
synchronize**, then choose **Save server** or **Save settings**.
The connection check runs automatically. Each saved connection
has its own selection, so the same workspace can use several servers.

In the server WUI, use **Settings → Sync → Server peers**. Select **Workspaces to
link** while creating a link, or expand a linked server and change **Workspaces
to sync** and **Incoming workspaces to accept**. Use **Workspace approvals** on
that same page to approve client requests or preapprove an incoming workspace ID.
The active workspace checkboxes under **Settings → Workspaces** control
which notes the WUI displays and its new-note destination. They do not select
the workspaces synchronized through API or peer links.

On each requesting device, choose **Review workspace sync** or open
**Settings → Sync**. **First sync** lists pending workspaces and their servers.
Choose **Start first sync** for each approved workspace. You can also
**Cancel request** or **Retry workspace request** after rejection.
Ordinary workspaces use server sign-in. Unlock protected workspaces when
prompted and store any new recovery key separately.

For server sync on Windows and Android, open Settings → Sync and edit the saved server. Enable Sync saved calculations and graphs for each workspace on both devices. Variables and functions use one separately selected workspace. A move does not copy their definitions. Folder sync alone does not transfer calculations. A calculation link works on another device once the matching record is available there.

The server can relay encrypted notes to other clients without opening them. Use a separate vault password for client-only workspace keys. Server sign-in allows the server to provide the workspace key. An optional MCP content grant lets an unlocked client return readable content.

To share workspace files directly with Syncthing, use **Connect workspace
folder** under **Workspaces**. See **Syncthing example** in Help & Docs.

In the server WUI, **Settings → Workspaces → Remove from server**
deletes only that server’s stored copy and clears its peer workspace selections.
Client and peer copies remain. The next client sync attempt automatically requests
approval again and pauses that workspace’s sync while retaining local notes.
After server approval, choose **Start first sync** on each device to restore sync.
Peer mirroring requires explicit approval on the link again. Removing a workspace
does not propagate a workspace deletion through the mesh.

All authenticated allowed users and groups share the tenant. Password-protected
workspaces use a shared vault password. The native app remembers transport keys
in private device-local storage. Existing optional native
vault protection remains available. In the WUI, activate multiple workspaces
under **Workspaces** to see their notes together and choose a default for new
notes. This selection belongs to the browser. Native clients sync their own
linked workspaces using their server credentials and workspace keys.
Server sign-in is the default for new workspaces and stores each
workspace key in the server database and backups. A separate vault password is
optional. Locked vaults require their own unlock while other workspaces stay
open. The encrypted browser caches and app shell support offline editing after
initial setup.

Default sync combines compatible offline edits and retains overlaps for the
same Basic/Advanced history review. Review-every-change and conflict choices
apply on each client. Calculator definitions and workspace names also retain
competing values for review. Errors retain the encrypted outbox for the next
successful sync.

Vault key controls create a new shared password and recovery key for future
writes. Old history keys remain inside the new encrypted bundle. Apps that were
offline preserve their edits; use Unlock updated vault with the new password or
recovery key to re-encrypt pending publications and resume. Remove disallowed
accounts/groups or machine credentials on the server separately. Previously
downloaded content cannot be revoked retroactively.

MCP content access is opt-in for each binding. Enabling it lets authorized MCP
callers request plaintext through the server while the app is unlocked. Keys stay
in the app. Closing/locking ends the grant. Server transport credentials alone
cannot decrypt notes.

The CQS server administrator guide covers storage configuration, backups and
offline restore.

See [Move or copy a saved calculation](calculations.md#calculation-workspaces) and the [server setup guide](hosted-server/README.md).
