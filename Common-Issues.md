Here are some common issues running mev-inspect and how to get around them

### "subprocess.CalledProcessError: Command '['docker', 'compose', 'up']' returned non-zero exit status 1."

This often means the code was updated in a way that breaks the current docker containers.

Rebuild the containers with:
```
docker compose build
```
And restart changed containers with
```
poetry run start -b
```