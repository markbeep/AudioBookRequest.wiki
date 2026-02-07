---
title: Docker Compose
intro: How to get started using Docker-Compose.
versions:
    abr: "<=1.9.0"
---

Docker-compose works the similar way as [Docker](./Docker).

The basic docker compose file is as follows:

```yaml
services:
  web:
    image: markbeep/audiobookrequest:1
    ports:
      - '8000:8000'
    volumes:
      - ./config:/config
```

If you want to add any environment variables, you can add them as explained
[here](https://docs.docker.com/compose/how-tos/environment-variables/set-environment-variables/).
It would look along the lines of this:

```yaml
services:
  web:
    image: markbeep/audiobookrequest:1
    ports:
      - '8000:5432'
    volumes:
      - ./config:/config
    environment:
      ABR_APP__PORT: 5432
      ABR_APP__OPENAPI_ENABLED: true
```
