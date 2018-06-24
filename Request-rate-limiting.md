In order to protect your LAPS passwords from mass-enumeration, it is recommended that you configure rate-limiting.

The LAPS web app allows you to limit requests based on IP address and/or user.

Rate limiting is controlled by the `<lithnet-laps>` element in the `web.config` file
```xml
<lithnet-laps rateLimitIP="true" rateLimitUser="true" requestsPerMinute="10" requestsPerHour ="50" requestsPerDay="100">
```
| Parameter | Allowed values |  Description |
| --- | --- | ---- |
| `rateLimitIP` | `true` `false`  | Turns on rate-limiting by IP address. The default value is `true` |
| `rateLimitUser`  | `true` `false`  | Turns on rate-limiting per user. The default value is `true` |
| `requestsPerMinute` | An integer greater than zero | The number of requests allowed per minute. The default value is 10 |
| `requestsPerHour` | An integer greater than zero | The number of requests allowed per hour. The default is 50 |
| `requestsPerDay` | An integer greater than zero| The number of requests allowed per day. The default is 100 |
| `rateLimitOnXffIP` | `true` `false` | Uses the IP address in the `X-Forwarded-For` header when considering rate-limiting. Only turn this on if your LAPS server is behind a load balancer or firewall that supports this header |
