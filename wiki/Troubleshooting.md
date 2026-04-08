# Troubleshooting

Common issues and their solutions when working with the dockerapp project.

## Connection Issues

### Cannot access the application at `localhost:5000`

**Symptoms:** Browser shows "connection refused" or "site can't be reached"

**Solutions:**

1. **Check if containers are running:**
   ```bash
   docker-compose ps
   ```
   Both `dockerapp` and `redis` should show status `Up`.

2. **Check container logs:**
   ```bash
   docker-compose logs dockerapp
   ```
   Look for any startup errors.

3. **Verify port mapping:**
   ```bash
   docker port <container_id> 5000
   ```
   Should show `0.0.0.0:5000`.

4. **Check if port 5000 is already in use:**
   ```bash
   lsof -i :5000
   # or
   netstat -tlnp | grep 5000
   ```
   If another process is using port 5000, stop it or change the port mapping in `docker-compose.yml`.

### Redis connection error in the Flask app

**Symptoms:** `redis.exceptions.ConnectionError: Error connecting to redis:6379`

**Solutions:**

1. **Ensure Redis is running:**
   ```bash
   docker-compose ps redis
   ```

2. **Check Redis logs:**
   ```bash
   docker-compose logs redis
   ```

3. **Verify network connectivity between containers:**
   ```bash
   docker-compose exec dockerapp ping redis
   ```

4. **Restart the stack:**
   ```bash
   docker-compose down
   docker-compose up -d
   ```

## Build Issues

### Docker build fails

**Symptoms:** `docker-compose up` or `docker build` fails

**Solutions:**

1. **Check Docker daemon is running:**
   ```bash
   docker info
   ```

2. **Clear Docker cache and rebuild:**
   ```bash
   docker-compose build --no-cache
   ```

3. **Check disk space:**
   ```bash
   docker system df
   ```
   Clean up if needed:
   ```bash
   docker system prune
   ```

### pip install fails during build

**Symptoms:** `Could not find a version that satisfies the requirement`

**Solutions:**

- The specified versions (`Flask==0.11.1`, `redis==2.10.5`) may not be available for newer Python versions. If upgrading Python, you may need to update package versions.

## Test Issues

### Tests fail with `ConnectionError`

**Symptoms:** `redis.exceptions.ConnectionError` when running `python test.py`

**Cause:** The tests import `app.py`, which tries to connect to Redis on startup. If Redis is not accessible at hostname `redis`, the connection fails.

**Solutions:**

1. **Run tests inside Docker:**
   ```bash
   docker-compose run dockerapp python test.py
   ```

2. **If running locally**, ensure Redis is running and accessible. You may need to temporarily modify `host='redis'` to `host='localhost'` in `app.py`.

### Tests pass but application doesn't work

**Solutions:**

1. Check that both containers are healthy:
   ```bash
   docker-compose ps
   ```

2. Verify the application logs for runtime errors:
   ```bash
   docker-compose logs -f dockerapp
   ```

## Docker Compose Issues

### `depends_on` doesn't wait for Redis to be ready

**Symptoms:** Flask app crashes because Redis isn't ready when the app starts.

**Explanation:** `depends_on` only waits for the container to **start**, not for the service inside to be **ready**. Redis usually starts fast enough, but in some cases, the app may start before Redis is accepting connections.

**Solutions:**

1. **Add a retry mechanism** in the application code
2. **Use a wait script** like [wait-for-it](https://github.com/vishnubob/wait-for-it):
   ```yaml
   dockerapp:
     command: ["./wait-for-it.sh", "redis:6379", "--", "python", "app.py"]
   ```

### `docker-compose` command not found

**Solutions:**

1. **Install Docker Compose:**
   ```bash
   # Using pip
   pip install docker-compose

   # Using the Docker Compose plugin
   docker compose version  # Note: no hyphen
   ```

2. **If using Docker Compose V2**, use `docker compose` (without hyphen) instead of `docker-compose`.

## CI/CD Issues

### CircleCI build fails at Docker login

**Symptoms:** `docker login` fails with authentication error

**Solutions:**

1. Verify environment variables are set in CircleCI project settings:
   - `DOCKER_HUB_EMAIL`
   - `DOCKER_HUB_USER_ID`
   - `DOCKER_HUB_PWD`

2. Ensure Docker Hub credentials are valid and not expired.

3. If using Docker Hub access tokens (recommended), use the token instead of a password.

### CircleCI build fails at `setup_remote_docker`

**Solutions:**

- This is a CircleCI infrastructure issue. Check [CircleCI status page](https://status.circleci.com/) for outages.
- Try re-running the build.

## General Tips

- Always check container logs first: `docker-compose logs -f`
- Use `docker-compose down` before `docker-compose up` when switching configurations
- If making changes to the Dockerfile, rebuild with `docker-compose up --build`
- Use `docker-compose exec <service> sh` to get a shell inside a running container for debugging
