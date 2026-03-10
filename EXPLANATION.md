## What was the bug?

The `request` method in `HttpClient` failed to refresh the OAuth2 token when
`oauth2Token` was set to a plain object (e.g., `{ accessToken: "stale", expiresAt: 0 }`).
As a result, no `Authorization` header was set for API requests.

## Why did it happen?

The refresh condition used `instanceof OAuth2Token` to guard the expiry check.
A plain object is truthy, so `!this.oauth2Token` is false, and since it is not
an instance of `OAuth2Token`, the expiry branch is also skipped — the refresh
never fires.

## Why does my fix solve it?

The updated condition adds `!(this.oauth2Token instanceof OAuth2Token)` as an
explicit branch. Now any non-null, non-OAuth2Token value triggers a refresh,
ensuring only a real, valid `OAuth2Token` instance is ever used.

## Edge case still not covered

If `refreshOAuth2()` sets a token whose `expiresAt` is already in the past
(e.g., due to clock skew between the client and auth server), the code would
attach an expired token as the Authorization header without retrying. No test
covers this scenario where a freshly refreshed token is immediately expired.
