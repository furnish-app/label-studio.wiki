1. Add `chmod 777 -R /usr/lib/python3/dist-packages/.wh.wheel-0.37.1.egg-info` (or other file if there are similar errors) before LS run in the file in deploy/heroku_run.sh

```bash
#!/bin/bash

readonly URI_REGEX='postgres:\/\/(.+):(.+)@(.+):(.+)\/(.+)'

[[ $DATABASE_URL =~ $URI_REGEX ]]
export POSTGRE_USER="${BASH_REMATCH[1]}"
export POSTGRE_PASSWORD="${BASH_REMATCH[2]}"
export POSTGRE_NAME="${BASH_REMATCH[5]}"
export POSTGRE_HOST="${BASH_REMATCH[3]}"
export POSTGRE_PORT="${BASH_REMATCH[4]}"
export DJANGO_DB='default'

chmod 777 -R /usr/lib/python3/dist-packages/.wh.wheel-0.37.1.egg-info

./deploy/docker-entrypoint.sh label-studio \
  --host ${HOST:-""} \
  --port ${PORT} \
  --username ${USERNAME} \
  --password ${PASSWORD}
```

2. In case the app tried to update the DB and fail, you might want to manually delete newly created indexes from the DB (see Heroku app logs for details)

3. Run DB migration manually in case there are any related errors
```bash
readonly URI_REGEX='postgres:\/\/(.+):(.+)@(.+):(.+)\/(.+)'

[[ $DATABASE_URL =~ $URI_REGEX ]]
export POSTGRE_USER="${BASH_REMATCH[1]}"
export POSTGRE_PASSWORD="${BASH_REMATCH[2]}"
export POSTGRE_NAME="${BASH_REMATCH[5]}"
export POSTGRE_HOST="${BASH_REMATCH[3]}"
export POSTGRE_PORT="${BASH_REMATCH[4]}"
export DJANGO_DB='default'

python3 /label-studio/label_studio/manage.py locked_migrate
```

4. If you're deploying a new version from a new branch, don't forget to add Procfile to the repo root dir:
```
web: /bin/sh -c ./deploy/heroku_run.sh
```