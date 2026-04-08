# Testing

## Test Suite (`app/test.py`)

The project includes unit tests that verify the Flask application's core functionality using Python's built-in `unittest` framework.

### Full Source

```python
import unittest
import app

class TestDockerapp(unittest.TestCase):

    def setUp(self):
        self.app = app.app.test_client()

    def test_save_value(self):
        response = self.app.post('/', data=dict(submit='save', key='2', cache_value='two'))
        assert response.status_code == 200
        assert b'2' in response.data
        assert b'two' in response.data

    def test_load_value(self):
        self.app.post('/', data=dict(submit='save', key='2', cache_value='two'))
        response = self.app.post('/', data=dict(submit='load', key='2'))
        assert response.status_code == 200
        assert b'2' in response.data
        assert b'two' in response.data

if __name__=='__main__':
    unittest.main()
```

## Test Details

### `setUp`

```python
def setUp(self):
    self.app = app.app.test_client()
```

Creates a Flask test client for each test. The test client simulates HTTP requests without running a real server.

### `test_save_value`

| Step | Action | Assertion |
|------|--------|-----------|
| 1 | POST to `/` with `submit=save`, `key=2`, `cache_value=two` | Status code is 200 |
| 2 | - | Response contains `'2'` (the key) |
| 3 | - | Response contains `'two'` (the saved value) |

This test verifies that:
- The save operation succeeds (HTTP 200)
- The key and value are reflected in the response HTML

### `test_load_value`

| Step | Action | Assertion |
|------|--------|-----------|
| 1 | POST to `/` with `submit=save`, `key=2`, `cache_value=two` | (Setup: save a value first) |
| 2 | POST to `/` with `submit=load`, `key=2` | Status code is 200 |
| 3 | - | Response contains `'2'` (the key) |
| 4 | - | Response contains `'two'` (the loaded value) |

This test verifies that:
- A previously saved value can be loaded back
- The load operation returns the correct key-value pair

## Running Tests

### Locally with Docker Compose

```bash
# Start the stack
docker-compose up -d

# Run tests
docker-compose run dockerapp python test.py
```

### In CI (CircleCI)

Tests run automatically on every push as part of the CI pipeline. See [[CI/CD Pipeline]] for details.

### Running Tests Directly (Without Docker)

If you have Python 3.5 and a running Redis instance:

```bash
cd app
python test.py
```

> **Note:** The Redis connection in `app.py` is configured to connect to `host='redis'`. When running outside Docker, you may need to modify this or set up a hostname alias.

## Test Coverage

| Feature | Covered | Test |
|---------|---------|------|
| Save key-value pair | Yes | `test_save_value` |
| Load key-value pair | Yes | `test_load_value` |
| GET request (default page) | Indirectly | Covered by save/load tests |
| Default key initialization | No | Not explicitly tested |
| Invalid/missing key handling | No | Not covered |
| Error handling (Redis down) | No | Not covered |

## Potential Improvements

- Add tests for `GET` requests to verify default key/value rendering
- Add tests for edge cases (empty key, empty value, non-existent key)
- Add integration tests that verify Redis connectivity
- Add error handling tests (e.g., Redis connection failure)
- Consider using `pytest` for more expressive test syntax
- Add test coverage reporting
