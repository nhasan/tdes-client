# tdes-client
TDES client for processing d-ATIS messages.

## Configuration

The client reads `tdesClient.conf` from its working directory, or, if there's
none, the example bundled from `src/main/resources/tdesClient.conf`. That
example holds placeholders only: put the real SWIM subscription and database
settings in a `tdesClient.conf` of your own, and never commit it.

In Docker, mount it at `/app/tdesClient.conf`:

```sh
docker run -v /path/to/tdesClient.conf:/app/tdesClient.conf:ro pr0t0n/tdes-client-flightintel
```

FlightIntel's deployment writes it from a template and a secrets file; see
[nms-client's deploy/](https://github.com/nhasan/nms-client/tree/main/deploy).
