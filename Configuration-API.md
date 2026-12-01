# Configuration API

CustomPBX uses an event envelope for requests over WebSocket and `POST /api/v1`. The examples below read Verto profile parameters. Send configuration requests using a token associated with a web user who has access to that event. Verto configuration events require an administrator.

## Make a POST request

Use the CustomPBX web listener and send `Content-Type: application/json`. Replace the sample token and profile ID with values from your instance.

```json
{
  "event": "[Config][Verto][Profile][Parameters][Get]",
  "data": {
    "token": "<API token>",
    "id": 42
  }
}
```

If the body is saved as `request.json`, send it to the API with the following command.

```bash
curl --request POST --header 'Content-Type: application/json'   --data @request.json https://pbx.example.net:8080/api/v1
```

An invalid envelope returns HTTP 400. An invalid or expired token returns HTTP 401. For an accepted request, check `MessageType` and the JSON response body. An event-level failure can appear there even when HTTP returns 200.

## Make a WebSocket request

Connect to the configured CustomPBX web route, which defaults to `/ws`. Use `wss://` when the web listener serves TLS. Send a unique `data.request_id` for each request you want to correlate. CustomPBX returns that value in the reply. Broadcasts can arrive on the same connection.

```json
{
  "event": "[Config][Verto][Profile][Parameters][Get]",
  "data": {
    "token": "<API token>",
    "id": 42,
    "request_id": "verto-parameters-42"
  }
}
```

For the web UI on a separate origin, set `webserver.origin_policy` to `allow_list` and list the exact frontend origins in `webserver.allowed_origins`. The default policy is `same_origin`.

## Interpret responses and deadlines

- `MessageType` identifies the response or event. Configuration queries return event data in `data`.
- `error` is human-readable. Use `error_code` for decisions in code. For example, `permission_denied` means the account lacks access to the event, and `dependency_unavailable` means a dependency could not complete the request.
- A response with `retryable: true` indicates the server considers a retry possible. For writes, check the current state when the result is uncertain.

On builds with context-aware configuration writes, shared configuration inserts and updates have a **12-second server deadline over WebSocket**. The browser waits up to **15 seconds**. The same operations over `POST /api/v1` inherit the HTTP request context, including its **60-second server deadline** and cancellation on client disconnect. The v0.3.1 release predates these configuration deadlines.

If an operation reaches its deadline, a reply that can still be sent reports `request_timeout`. An insert or move canceled while waiting for a PostgreSQL lock rolls back. Position and field updates in the same ORM call commit in one transaction. If a timeout or disconnect leaves the result uncertain, reload the relevant list before submitting the write again. The database may already have committed it.

For earlier endpoint examples, see the [older API reference](https://zusrut.github.io/slate/).
