https://mariushosting.com/synology-install-tiddlywiki-with-portainer/



```
services:
  tiddlywiki:
    container_name: TiddlyWiki
    image: jbardi/tiddlywiki5-lazy-images:latest
    security_opt:
      - no-new-privileges:false
    environment:
     USERNAME: <span><strong>marius</strong></span>
     PASSWORD: <span><strong>mariushosting</strong></span>
    volumes:
      - /volume1/docker/tiddlywiki:/var/lib/tiddlywiki:rw
    ports:
      - 5645:8080
    restart: on-failure:5
```

## 
