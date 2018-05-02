```
docker run \
    -d \
    --name dittoBot \
    --restart=always \
    -v /home/data/domains/sittardgo.nl/dcbots/dittobot:/usr/src/app \
node:10.0.0 node /usr/src/app/index.js

docker run \
    -d \
    --name raidJoinBot \
    --restart=always \
    -v /home/data/domains/sittardgo.nl/dcbots/raidjoinbot:/usr/src/app \
node:10.0.0 node /usr/src/app/index.js
```