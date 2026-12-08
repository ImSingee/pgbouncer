# PgBouncer 1.26.1 without session_authorization tracking

PgBouncer 1.26.1 (tag `pgbouncer_1_26_1`) with one change: `session_authorization`
is no longer in the fixed list of tracked parameters (`src/varcache.c`,
`init_var_lookup`).

The image, `ghcr.io/imsingee/pgbouncer`, is `edoburu/pgbouncer:v1.26.1-p0`
with only `/usr/bin/pgbouncer` replaced (`Dockerfile`): its user (postgres,
uid 70), entrypoint, paths, `psql` and system CAs are edoburu's.
`.github/workflows/lobehub-image.yml` builds it for amd64 and arm64 on every
push to a `lobehub/**` branch.

## Why

With a forced user per database (`user=` and `password=` in `[databases]`), a
`RELOAD` that changes that user disconnects every client that logged in
before it, on its next transaction:

```
varcache_apply: SET session_authorization='<old user>';
varcache_apply failed: ERROR: permission denied to set session authorization "<old user>"
C-...: closing because: invalid server parameter
```

1. At login, `welcome_client` calls `varcache_fill_unset`, which copies every
   tracked parameter the client did not set from the pool's first server
   connection, `session_authorization` included: the old user.
2. The `RELOAD` updates the forced user's credentials in place
   (`force_user_credentials`), so the same pool now logs in as the new user,
   and its server connections report the new `session_authorization`.
3. On the client's next transaction `varcache_apply` sees the two differ and
   sends `SET session_authorization='<old user>'`. Only a superuser may; if the
   new server does not have the old role, it fails with `role ... does not
   exist` instead. PgBouncer closes the server and the client.

That covers every client connected at the `RELOAD`, every query queued during
a `PAUSE` around it, and every client that logged in between `PAUSE` and
`RELOAD`. Where no user is a superuser, as on managed PostgreSQL services, no
client can change its session authorization, so tracking it buys nothing. The
other tracked parameters can be set by any user.

## What else changes

- `varcache_apply`, `varcache_set_canonical`, `varcache_apply_startup`,
  `varcache_fill_unset` and `varcache_add_params` iterate the tracked
  parameters; they no longer touch `session_authorization`. The other
  parameters keep their indexes (it was last in the list).
- The server's `session_authorization` ParameterStatus at login is no longer
  cached in the pool's `orig_vars`; `add_welcome_parameter` writes it into
  the welcome message as for any untracked parameter, so clients still receive
  it at login.
- A client that sends `session_authorization` as a startup parameter is
  refused as an unsupported startup parameter, like any untracked one.
- A superuser client that runs `SET SESSION AUTHORIZATION` in transaction mode
  would leak it to the next client on that server connection, which is what
  upstream tracks it for. Do not use this build with superuser clients.
- `track_extra_parameters = session_authorization` restores upstream's
  behaviour, the bug included.

Tests (`test/test_misc.py`): `test_session_authorization_tracked` now opts in
through `track_extra_parameters`, and
`test_forced_user_change_keeps_logged_in_clients` reproduces the failure; it
fails on upstream 1.26.1.

## When to go back to upstream

When an upstream release stops re-applying a value a client only inherited
from the welcome message of a pool that has since been tagged dirty, or drops
`session_authorization` from the fixed list.
