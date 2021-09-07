# Via Remote Docs Docker Image on Remote Server

1. Deploy branch on available development server for the relevant project.

# Via Remote Docs Docker Image on Local Portal

> __Warning__: These steps have __not__ been thoroughly verified.

1. Have an existing [Core-Portal](https://github.com/TACC/Core-Portal).
1. (If docker containers are running) Stop (i.e. bring `down`) the dockers.
1. In the relevant `docker-compose` config file, update the `services`:`docs`:`image` value to a provided docker image tag.

    <details><summary>Alternative</summary>

    - To ensure you have the latest image, run: `docker-compose -f ./server/conf/docker/docker-compose-dev.all.debug.yml pull docs` ([source](https://tacc-team.slack.com/archives/GQW4Q8HLG/p1631031627060300?thread_ts=1631027501.056500&cid=GQW4Q8HLG))

    </details>

1. [Rebuild the `docs` docker container _without cache_][rebuild-container].

    <details><summary>Steps</summary>

    ```
    docker-compose -f server/conf/docker/docker-compose-dev.all.debug.yml up --force-recreate --no-deps -d docs
    ```

    </details>

1. Start (i.e. bring `up`) the docker containers.


[rebuild-container]: https://stackoverflow.com/a/50802581/11817077