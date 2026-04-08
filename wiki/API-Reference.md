# API Reference

The dockerapp exposes a single web endpoint that handles both reading and writing key-value pairs through an HTML form interface.

## Endpoint

### `GET /`

Renders the main page with the default key and its cached value.

**Response:** HTML page with the key-value form

| Field | Value |
|-------|-------|
| `key` | Default key (`'1'`) |
| `cache_value` | Value stored in Redis for key `'1'` (initialized as `'one'`) |

**Example:**

```
GET http://localhost:5000/
```

Returns the HTML form pre-populated with key `1` and value `one`.

---

### `POST /`

Performs a save or load operation based on the submitted form data.

#### Save Operation

Stores a key-value pair in Redis.

**Form Data:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `submit` | string | Yes | Must be `"save"` |
| `key` | string | Yes | The key to store |
| `cache_value` | string | Yes | The value to associate with the key |

**Example:**

```
POST http://localhost:5000/
Content-Type: application/x-www-form-urlencoded

submit=save&key=mykey&cache_value=myvalue
```

**Response:** HTML page showing the saved key and value.

**Behavior:**
1. Stores `cache_value` in Redis under `key`
2. Retrieves the stored value
3. Renders the page with the updated key and value

---

#### Load Operation

Retrieves a value from Redis by key.

**Form Data:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `submit` | string | Yes | Must be `"load"` |
| `key` | string | Yes | The key to look up |

**Example:**

```
POST http://localhost:5000/
Content-Type: application/x-www-form-urlencoded

submit=load&key=mykey
```

**Response:** HTML page showing the key and its cached value (or `None` if the key doesn't exist).

**Behavior:**
1. Reads the value from Redis for the given key
2. Decodes the value from bytes to UTF-8 string
3. Renders the page with the key and retrieved value

## Redis Operations

The application uses the following Redis commands internally:

| Operation | Redis Command | Python Method | Description |
|-----------|--------------|---------------|-------------|
| Save | `SET key value` | `cache.set(key, value)` | Store a key-value pair |
| Load | `GET key` | `cache.get(key)` | Retrieve value by key |

## Response Format

All responses are HTML pages rendered from the `index.html` template. The response includes:

- A text input pre-filled with the current `key`
- A text input pre-filled with the current `cache_value`
- A "load" submit button
- A "save" submit button

## Default Initialization

On application startup, the following default entry is created:

| Key | Value |
|-----|-------|
| `1` | `one` |

This ensures the form always has data to display on the first `GET` request.

## Error Handling

- If a key does not exist in Redis, `cache_value` is set to `None` and displayed as empty in the form
- No explicit error handling is implemented for Redis connection failures
- The application relies on Flask's default error handling for unexpected errors
