# Prometheus telemetry setup

1. Install/update dependencies from the project root:
   ```bash
   npm install
   ```
2. Start the NestJS application:
   ```bash
   npm run start:dev
   ```
3. Open `http://localhost:3030/metrics`. The response should contain Prometheus text metrics, including Node.js process memory, CPU time, and process start-time metrics.
4. Start Prometheus using this configuration file:
   ```bash
   prometheus --config.file=prometheus.yml
   ```
5. Open `http://localhost:9090/targets` and check that the `boonese-gamestore` target is `UP`.

The scrape interval is configured to 5 seconds. This config assumes Prometheus runs directly on the same machine as NestJS. If Prometheus runs inside Docker, replace `localhost:3030` with `host.docker.internal:3030` (or the appropriate service hostname in the Docker network).
