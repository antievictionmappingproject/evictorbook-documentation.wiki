# Guide

This guide summarizes the steps needed to build and run the Evictorbook app locally from
source code, with steps for troubleshooting common problems.

## Dev Environment

1. **Install requirements**: We use a Docker containerized set-up to ensure that all developers have similar set-ups. If you haven't used these tools before, check out the overviews [here](https://docs.docker.com/guides/get-started/) for Docker, and [here](https://docs.docker.com/compose/) for Docker Compose. The minimal tools you'll need are:
- [Docker](https://docs.docker.com/install/) (version >= 20.10.0)
- [Docker Compose](https://docs.docker.com/compose/install/) (version >= 2.0.0)
- Git

2. **Clone repo**: Download or clone the repository using `git clone https://github.com/antievictionmappingproject/Evictorbook.git`. Make sure you are on the `main` branch before continuing

3. **Set access keys**: If you haven't been shared your access keys yet, ask someone on #evictorbook-app in Slack for an AWS IAM role with access to the AEMP S3 bucket. In the root directory, create a `.env` file with your AWS credentials, using the following:

   ```
   AWS_ACCESS_KEY_ID=YOUR_ACCESS_KEY
   AWS_SECRET_ACCESS_KEY=YOUR_SECRET_ACCESS_KEY
   ```

4. **Spin up the app**. Run `docker compose up`, which will launch 2 containers: an `app` container and a `postgis` container. *It is normal for this step to take several minutes*. Once this completes, the app should be available at `localhost:3000` in a browser.

5. For edits, tear downs, or re-builds, run `docker compose down -V` and re-run `docker compose up`

# Troubleshooting

1. Missing Dependencies

- You may get a build-time error about missing dependencies occasionally
- This is normal when pulling down or switching to a branch that has new NPM
  dependencies that are not installed locally
- Running `NPM install` in a terminal will `NOT` work since docker stores npm modules in a special volume outside of the code repository and special commands are required to update it.

  `Run these commands verbatim in the command line, while in the root project directory:`

      1. docker compose run --no-deps app npm install
      2. docker container restart app

1. If you get a Proxy error while the site is running, one thing you can try is:

   1. `docker container restart app`

   * Note: the cause of this error can be upstream in the api container or in the database as well, so restarting the UI container will only work if the other containers are healthy.

1. The nuclear options. Docker isn't working and the problem or error isn't listed above

   1. Docker Container Reset

      This rebuilds containers and thus the working state for the app. This is sufficient for most problems.

      1. `docker compose down`
      1. `docker compose up`

   1. Total Docker Reset

      Removes and rebuilds everything docker-related. This takes a while since images will need to be downloaded again. Usually only needed when changes have been made to a Dockerfile.

      A new option to completely wipe and reload everything is:

      1. Ensure that you are on the correct branch (ie, staging)
      1. `npm run wipe` from the evictorbook repo root folder
      1. `docker compose up`

      You may also use the classic options:

      1. `docker-compose down`
      1. Clear out Docker, two options:

         1. In Docker Desktop manually delete Evictorbook containers, images, and volumes

         1. Run:

            1. `docker system prune -af --volumes` AND

            (Note that the prune command removes _everything_ from Docker)

      1. Delete "load_data/neo4j-import-done.flag" and any other files in
         "load_data" and "neo4j_data" if they exist in the repo
      1. `docker compose up`

      If a total reset does not resolve the problem then it is likely to be a code problem and the git branch may need to be restored to match origin. Be sure to switch to the 'staging' branch before running `docker-compose up`

1. If you still need help, feel free to post on Anti-Eviction Mapping Project
   Slack; someone is usually around to help.