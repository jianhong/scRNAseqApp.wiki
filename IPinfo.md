# User IP Information

scRNAseqApp can collect the user's IP address from the HTTP request headers. The application checks the following variables:

```text
HTTP_X_REAL_IP
HTTP_X_FORWARDED_FOR
HTTP_CLIENT_IP
```

If any of these variables contains a valid IP address, the application records that IP address as part of the user's information. If no valid IP address is found, the application records `127.0.0.1` as an indicator that the user's IP address is unknown.

## Server Configuration

When deploying scRNAseqApp behind a reverse proxy, load balancer, or other proxy server, make sure that the original client IP address is forwarded to the application through either:

```text
X-Real-IP
```

or:

```text
X-Forwarded-For
```

Without these headers, the application may only see the IP address of the proxy server rather than the actual user's IP address.

To verify that your server is configured correctly, run the following command and check whether the response headers contain `X-Forwarded-For` or `X-Real-IP` information:

```bash
curl -v https://your.shiny.server > /dev/null
```

If the expected header is not present, check your reverse proxy or load balancer configuration to ensure that the original client IP address is being forwarded to the Shiny server.

## Additional IP Information

scRNAseqApp can optionally associate additional geographic information with a user's IP address, such as:

* Latitude
* Longitude
* Region
* City
* Country

This information can be obtained from a third-party IP geolocation database.

The additional information can be merged into the application's user information table based on the user's IP address.

### IP Location Database

The IP geolocation data should be prepared in advance and stored in:

```text
db/database.sqlite
```

The table name is specified by:

```r
.globals$IPlocationTablename
```

For example, if `.globals$IPlocationTablename` is set to `iptable` (default), the application expects the corresponding table to be available in:

```text
db/database.sqlite
```

### IP Address Conversion

scRNAseqApp converts IPv4 addresses into their 32-bit unsigned integer representation using the standard IPv4 address-to-integer conversion used by IP geolocation databases. Each IPv4 address is represented as four 8-bit octets and converted using:

```text
IP = A.B.C.D

IP_integer = A × 256³ + B × 256² + C × 256 + D
```

The resulting integer is used to identify the corresponding IP range in the local IP location database. The application then retrieves the geographic information associated with the corresponding IP range, which is stored in the `from` and `to` fields of the database table.

The application uses this binary representation to perform IP location lookups against the prepared database table. Therefore, the IP location database must use the corresponding IP-to-binary representation and data structure expected by scRNAseqApp.

This approach allows scRNAseqApp to perform IP location lookups locally against the SQLite database without requiring a real-time request to an external IP geolocation service.

> **Important:** The third-party IP location data must be prepared in a compatible format before it can be used by scRNAseqApp. Simply downloading an IP location database does not necessarily make it directly compatible with the application's lookup process.

## Privacy Policy

If IP addresses or IP-derived geographic information are collected, the application's [Privacy Policy](Policy) must be updated accordingly.

The policy should clearly describe:

* That the application collects IP addresses
* The purpose of collecting the IP address
* Whether IP addresses are used to determine approximate geographic information
* What additional geographic information is stored
* Whether a third-party IP geolocation database is used
* How the collected information is stored and used

Please ensure that the Privacy Policy accurately reflects the actual data collection, processing, and storage implemented by your deployment.
