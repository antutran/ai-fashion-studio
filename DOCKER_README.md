# Run with Docker

```bash
docker-compose up --build     # first run, takes a few minutes
docker-compose up -d          # run in the background
docker-compose logs -f        # follow the logs
docker-compose down           # stop
```

- Web page: http://localhost:3000
- API: http://localhost:8000

From another device on the same network, use the IP address of the computer instead of `localhost` and allow ports 3000 and 8000 in the firewall.
