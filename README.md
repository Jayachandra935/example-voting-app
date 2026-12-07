## Vote Docker PR Smoke Test

### What This Check Verifies
The GitHub Actions workflow (`.github/workflows/vote-smoke-test.yml`) runs automatically on pull requests targeting the default branch (`opened`, `synchronize`, `reopened`) and verifies that the `vote` service:
1. Builds cleanly using the existing `./vote/Dockerfile` (default final stage) with `./vote` as the build context.
2. Starts a container from the newly built image with container port `80` published to host port `127.0.0.1:8080`.
3. Serves `HTTP 200` on `GET /` within a bounded 30-second startup timeout.

If the container exits early, fails to respond, or returns a non-200 status code, the workflow captures container state and `docker logs` for troubleshooting, removes the test container, and fails the CI check. No deployment secrets are required and no image is published.

### Baseline, Tested Commit, and Tool Versions
- **Assessment baseline commit:** `63e9150ca17af4ed05880d4245e486481f73fcb4`
- **Tested workflow commit (PR head SHA):** `17542944529e7626d07f4e30bdfc911fc63c0e7d` *(this README documentation commit sits directly on top and triggers a fresh CI run)*
- **CI merge checkout SHA:** `8b30bb874d06a7469cb2a28ab6bc31f2c78a8b8d`
- **Runner:** GitHub-hosted `ubuntu-24.04`
- **Docker:** `Docker version 28.0.4, build b8034c0`
- **curl:** `curl 8.5.0 (x86_64-pc-linux-gnu)`

### How to Rerun
- **In GitHub Actions:** Push a new commit to the PR branch, close and reopen the PR, or open the **Actions** tab and click **Re-run all jobs** on the workflow run.
- **Locally (requires Docker and curl):**
  ```bash
  docker build -f ./vote/Dockerfile -t vote-smoke-test:local ./vote
  docker run -d --name vote-smoke-test -p 127.0.0.1:8080:80 vote-smoke-test:local
  curl -i [http://127.0.0.1:8080/](http://127.0.0.1:8080/)
  docker rm -f vote-smoke-test
  

# Example Voting App

A simple distributed application running across multiple Docker containers.

## Getting started

Download [Docker Desktop](https://www.docker.com/products/docker-desktop) for Mac or Windows. [Docker Compose](https://docs.docker.com/compose) will be automatically installed. On Linux, make sure you have the latest version of [Compose](https://docs.docker.com/compose/install/).

This solution uses Python, Node.js, .NET, with Redis for messaging and Postgres for storage.

Run in this directory to build and run the app:

```shell
docker compose up
```

The `vote` app will be running at [http://localhost:8080](http://localhost:8080), and the `results` will be at [http://localhost:8081](http://localhost:8081).

Alternately, if you want to run it on a [Docker Swarm](https://docs.docker.com/engine/swarm/), first make sure you have a swarm. If you don't, run:

```shell
docker swarm init
```

Once you have your swarm, in this directory run:

```shell
docker stack deploy --compose-file docker-stack.yml vote
```

## Run the app in Kubernetes

The folder k8s-specifications contains the YAML specifications of the Voting App's services.

Run the following command to create the deployments and services. Note it will create these resources in your current namespace (`default` if you haven't changed it.)

```shell
kubectl create -f k8s-specifications/
```

The `vote` web app is then available on port 31000 on each host of the cluster, the `result` web app is available on port 31001.

To remove them, run:

```shell
kubectl delete -f k8s-specifications/
```

## Architecture

![Architecture diagram](architecture.excalidraw.png)

* A front-end web app in [Python](/vote) which lets you vote between two options
* A [Redis](https://hub.docker.com/_/redis/) which collects new votes
* A [.NET](/worker/) worker which consumes votes and stores them in…
* A [Postgres](https://hub.docker.com/_/postgres/) database backed by a Docker volume
* A [Node.js](/result) web app which shows the results of the voting in real time

## Notes

The voting application only accepts one vote per client browser. It does not register additional votes if a vote has already been submitted from a client.

This isn't an example of a properly architected perfectly designed distributed app... it's just a simple
example of the various types of pieces and languages you might see (queues, persistent data, etc), and how to
deal with them in Docker at a basic level.
