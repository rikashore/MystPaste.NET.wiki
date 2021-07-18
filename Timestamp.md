## Converting expiration dates to a DateTimeOffset ##

When getting expiration info about a paste, a ulong representing the [unix](https://en.wikipedia.org/wiki/Unix_time) timestamp for when it expires.

To convert it to a `DateTimeOffset` simply use the `FromUnixSeconds` method

```cs
var expirationInfo = await myst.Time.GetExpiresWhenTimestamp(123456789, ExpiresIn.OneDay);

var dto = DateTimeOffset.FromUnixSeconds(expirationInfo.ExpirationDate);
```