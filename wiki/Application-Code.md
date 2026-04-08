# Application Code

## Main Application (`app/app.py`)

The Flask application is the core of the project. It provides a simple web interface for storing and retrieving key-value pairs from Redis.

### Full Source

```python
from flask import Flask, request, render_template
import redis

app = Flask(__name__)
default_key = '1'
cache = redis.StrictRedis(host='redis', port=6379, db=0)
cache.set(default_key, "one")

@app.route('/', methods=['GET', 'POST'])
def mainpage():
    key = default_key
    if 'key' in request.form:
        key = request.form['key']

    if request.method == 'POST' and request.form['submit'] == 'save':
        cache.set(key, request.form['cache_value'])

    cache_value = None
    if cache.get(key):
        cache_value = cache.get(key).decode('utf-8')

    return render_template('index.html', key=key, cache_value=cache_value)

if __name__ == '__main__':
    app.run(host='0.0.0.0')
```

### Code Walkthrough

#### Imports and Initialization

```python
from flask import Flask, request, render_template
import redis

app = Flask(__name__)
default_key = '1'
cache = redis.StrictRedis(host='redis', port=6379, db=0)
cache.set(default_key, "one")
```

- **Flask** is initialized as the web framework
- **redis.StrictRedis** creates a connection to the Redis server at hostname `redis` (resolved by Docker networking) on port `6379`
- A default key-value pair (`'1'` → `'one'`) is inserted at application startup

#### Route Handler

```python
@app.route('/', methods=['GET', 'POST'])
def mainpage():
```

The single route `/` handles both `GET` and `POST` requests. This is the only endpoint in the application.

#### Key Resolution

```python
key = default_key
if 'key' in request.form:
    key = request.form['key']
```

- On `GET` requests, the default key (`'1'`) is used
- On `POST` requests, the key from the form input is used

#### Save Logic

```python
if request.method == 'POST' and request.form['submit'] == 'save':
    cache.set(key, request.form['cache_value'])
```

When the user clicks "save", the application stores the value in Redis using `cache.set(key, value)`.

#### Load Logic

```python
cache_value = None
if cache.get(key):
    cache_value = cache.get(key).decode('utf-8')
```

The current value for the key is retrieved from Redis. Since Redis returns bytes, `.decode('utf-8')` converts it to a Python string.

#### Template Rendering

```python
return render_template('index.html', key=key, cache_value=cache_value)
```

The `index.html` template is rendered with the current `key` and `cache_value` passed as context variables.

#### Application Entry Point

```python
if __name__ == '__main__':
    app.run(host='0.0.0.0')
```

Binds to `0.0.0.0` so the server is accessible from outside the container (required for Docker port mapping).

## HTML Template (`app/templates/index.html`)

```html
<html>
  <head>
    <title>key value lookup service</title>
  </head>
  <body>
    <form method="POST">
      <input type="text" name="key" value={{ key }}>
      <input type="text" name="cache_value" value={{ cache_value }}>
      <input type="submit" name="submit" value="load">
      <input type="submit" name="submit" value="save">
    </form>
  </body>
</html>
```

### Template Details

| Element | Name | Purpose |
|---------|------|---------|
| Text Input | `key` | Enter/display the Redis key |
| Text Input | `cache_value` | Enter/display the cached value |
| Submit Button | `submit=load` | Load value for the given key from Redis |
| Submit Button | `submit=save` | Save the value to Redis under the given key |

The template uses Jinja2 syntax (`{{ key }}`, `{{ cache_value }}`) to pre-populate the form fields with current values from the server.

## Key Concepts

- **StrictRedis:** The Python Redis client used for all Redis operations. It enforces strict typing and is the recommended client interface.
- **`host='redis'`:** Docker Compose DNS resolution allows services to reference each other by service name.
- **`db=0`:** Uses Redis database index 0 (the default database).
- **`decode('utf-8')`:** Redis stores and returns data as bytes; decoding is necessary for string display in templates.
