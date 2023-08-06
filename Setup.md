# Guide

## Evictorbook Setup

This guide summarizes the steps needed to build and run `Evictorbook` from
source code, with steps for troubleshooting common problems.

**Note: Double check which branch you're on when you're first getting set up.
You most likely want to be working off of the staging branch. Building the
production branch immediately followed by the staging branch can cause problems
with your dev environment - it's best to avoid it!**

### Dev Environment

1. Download or clone the repository:
   `https://github.com/antievictionmappingproject/Evictorbook.git`

1. Switch to the `STAGING` branch (IMPORTANT) <br/><br/> The `STAGING` branch is
   the `correct branch` to work from for anyone new to the project Building the
   production branch immediately followed by the staging branch
   `can cause problems` with your dev environment <br/><br/>
1. Install Docker

   Setup in Linux:

   ```
   sudo apt-get -y install docker-engine
   sudo usermod -aG docker $USER
   sudo reboot
   ```

   For other operating systems, please refer to the appropriate
   [Docker setup guide](https://docs.docker.com/get-docker/).

1. First, ensure that you have an AWS IAM role with access to the AEMP S3
   bucket. In the root directory, create a `.env` file with your AWS
   credentials, using the following:

   ```
   AWS_ACCESS_KEY_ID=YOUR_ACCESS_KEY
   AWS_SECRET_ACCESS_KEY=YOUR_SECRET_ACCESS_KEY
   ```

   At your discretion, you may choose to set the DB_SIZE
   variable to "full" if you would like to download the full
   neo4j database. Otherwise, a test database much smaller in
   size will be downloaded.

1. Run the default Docker-Compose script. This will launch 3 containers: the UI,
   the api server, and a local Neo4j database for testing and development.

   ```
   docker-compose up
   ```

   `It is normal for this step to take several minutes`

   Once this completes, the app is available at `localhost:3000`, the Neo4J
   browser at `localhost:7474`, and the REST API at `localhost:4000/api`.

   For edits, tear downs, or re-builds `docker-compose down -V` and manually
   delete the _neo4j-import-done.flag_ file in the <u>load_data</u> folder
   and delete all other content within <u>load_data</u>

### Using Test Database

In either the Development Environment or Production environment set-ups, you can
optionally specify a Neo4j endpoint for use in testing experimental API queries.

The main use case for this is during transitions between database verions -- the
test database can be run on a remote EC2, and then in both local development and
in the staging environment, the test queries will be run against the new
database. Test queries should be integrated as the default queries before being
pushed to the production instance, however.

To enable this, comment in the `NEO4J_URI_TEST` docker flag and export the test
Neo4j endpoint as the environment variable `DB_ENDPOINT_TEST`. Be sure it
references a current neo4j instance. E.g.

```
export DB_ENDPOINT_TEST=ec2-01-234-56-789.us-west-2.compute.amazonaws.com
```

To disable using the test database, unset the environment variable.

```
unset DB_ENDPOINT_TEST
```

# Troubleshooting

1. Missing Dependencies

- You may get a build-time error about missing depencencies occassionally
- This is normal when pulling down or switching to a branch that has new NPM
  dependencies that are not installed locally
- Running `NPM install` in a terminal will `NOT` work since docker stores npm modules in a special volume outside of the code repository and special commands are required to update it.

  `Run these commands verbatim in the command line, while in the root project directory:`

      The UI or frontend container (ui):

      1. docker-compose run --no-deps ui npm install
      1. docker container restart ui

      The API or backend container (api):

      1. docker-compose run --no-deps api npm install
      1. docker container restart api

1. If you encounter a `java.lang.RuntimeException` during start-up on the
   `neo4j_dev_db` container, you likely need to run:

   1. `docker-compose down`
   1. `docker-compose up`

1. If you get a Proxy error while the site is running, one thing you can try is:

   1. `docker container restart ui`

   * Note: the cause of this error can be upstream in the api container or in the database as well, so restarting the UI container will only work if the other containers are healthy.

1. **The infinite startup crash loop**

   See "Updating Dependencies" above. If all else fails, you _can_ nuke Docker
   by peforming a Docker Container Reset below.

   The infinite loop can also be caused by insufficient memory where Neo4j is unable to get enough memory to start up, so it crashes and Docker keeps trying to start it up again. An 8GB machine should be able to run this project and a few browser tabs but not a great deal more. Try to run the `docker-compose up` command with as little running on the machine as possible.

   Follow the instructions under "Total Docker Reset" in the next step.

1. The nuclear options. Docker isn't working and the problem or error isn't listed above

   1. Docker Container Reset

      This rebuilds containers and thus the working state for the app. This is sufficient for most problems.

      1. `docker-compose down`
      1. `docker-compose up`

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
      1. `docker-compose up`

      If a total reset does not resolve the problem then it is likely to be a code problem and the git branch may need to be restored to match origin. Be sure to switch to the 'staging' branch before running `docker-compose up`

1. If you still need help, feel free to post on Anti-Eviction Mapping Project
   Slack; someone is usually around to help.