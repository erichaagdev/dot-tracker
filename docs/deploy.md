# Deploying Dot Tracker

Dot Tracker runs on Cloud Run in `us-central1`, keeps its data in Cloud SQL for PostgreSQL 18 and reads its secrets from Secret Manager. Every push to `main` deploys it. `docs/plans/technical-plan.md` explains why it's set up this way, and this file holds the commands.

## The setup

The app shares one Google Cloud project with the owner's other small apps. Terraform manages that project from a private infrastructure repository, so a change to anything below except the running image and the secret values is a pull request there.

- The Cloud Run service `dot-tracker`, running as the service account `dot-tracker`, with 1 GiB of memory and between 0 and 2 instances
- The service's own address, a subdomain mapped to it
- The database and user `dot-tracker` on the shared Cloud SQL instance `shared`
- The secrets `dot-tracker-database-password`, `dot-tracker-google-client-id`, `dot-tracker-google-client-secret` and `dot-tracker-admin-emails`
- The shared Artifact Registry repository `apps`, which keeps an image for 30 days and always keeps the newest 10
- The service account `dot-tracker-deploy`, which only runs on `main` of this repository can act as

Three things are made by hand. The Google sign-in screen and the OAuth client named Dot Tracker live in the Cloud Console, since neither `gcloud` nor Terraform can make a web client, and the secrets other than the database password get their values there. The client's redirect URI is the app's address followed by `/login/oauth2/code/google`.

The workflow finds the project through the GitHub secrets `GCP_PROJECT_ID` and `GCP_PROJECT_NUMBER`, which GitHub masks in the logs. The repository is public, because GitHub runs a public repository's workflows on a 4-core runner with 16 GB at no cost. On the 2-core runner with about 8 GB that a private repository gets, the native build ran short of memory and didn't finish within an hour.

The commands below need `gcloud` signed in to the owner's personal Google account, with these set in the terminal.

```sh
export CLOUDSDK_CORE_PROJECT=<project id>
REGION=us-central1
```

## Redeploying

Every push to `main` deploys through `.github/workflows/deploy.yml`, and its `workflow_dispatch` trigger lets `gh workflow run deploy.yml` or the Run workflow button on the Actions tab deploy `main` again without a new commit. That's the way to redeploy without a push, since on an Apple silicon Mac the amd64 native image builds under emulation, which takes about 9 minutes. A failed build or test stops the run before anything is pushed, and the running version keeps serving. Pushes that land while a run is going wait for it, and only the newest of them deploys next.

To deploy from this machine anyway, build, push and deploy by hand.

```sh
gcloud auth configure-docker $REGION-docker.pkg.dev
IMAGE=$REGION-docker.pkg.dev/$CLOUDSDK_CORE_PROJECT/apps/dot-tracker
./gradlew bootBuildImage
TAG=$(git rev-parse --short HEAD)
docker tag dot-tracker:latest $IMAGE:$TAG
docker push $IMAGE:$TAG
gcloud run deploy dot-tracker --image=$IMAGE:$TAG --region=$REGION
```

Only the image changes. Memory, probes, scaling, the service account, the environment variables and the secrets all carry over from the running revision. Flyway runs any new migration when the new revision starts, and if the migration fails, the revision never passes its startup probe and the previous one keeps serving. An applied Flyway migration never changes, so every schema change is a new `V<n>__<description>.sql`.

To go back to an earlier version, deploy one of the tags Artifact Registry kept, which `gcloud artifacts docker tags list $IMAGE` lists.

## Changing a secret

The next deploy picks up a new value. `read -rs` waits silently for you to paste the value and press Enter, and `printf` keeps a trailing newline out of it. Leave the secret's first version alone, since Terraform manages it.

```sh
read -rs VALUE
printf '%s' "$VALUE" | gcloud secrets versions add dot-tracker-google-client-secret --data-file=-
unset VALUE
gh workflow run deploy.yml
```

## When signing in fails

The app never uses its Google credentials until someone signs in, so a mistake in them doesn't stop it from starting and only shows at sign-in.

- A wrong client ID stops at a Google error page saying "Error 401: invalid_client" and "The OAuth client was not found." Check `dot-tracker-google-client-id`.
- A redirect URI that isn't registered stops at a Google error page saying "Error 400: redirect_uri_mismatch", whose details show the URI the app sent. It usually means the app was opened at Cloud Run's own `run.app` address.
- A wrong client secret, a secret with a stray newline, or an email missing from `dot-tracker-admin-emails` all come back to the sign-in screen with "That Google account isn't in the group yet, or signing in didn't finish."

Spring Security logs why a sign-in failed only at trace level. To tell a bad secret, whose error mentions `invalid_client`, from an email that isn't let in, whose error mentions `not_invited`, turn trace logging on, sign in again, read the logs and turn it off again.

```sh
gcloud run services update dot-tracker --region=$REGION \
  --update-env-vars=LOGGING_LEVEL_ORG_SPRINGFRAMEWORK_SECURITY=TRACE
gcloud run services update dot-tracker --region=$REGION \
  --remove-env-vars=LOGGING_LEVEL_ORG_SPRINGFRAMEWORK_SECURITY
```

## Reading logs

The newest entries come first.

```sh
gcloud run services logs read dot-tracker --region=$REGION --limit=100
gcloud run services logs read dot-tracker --region=$REGION --log-filter='severity>=WARNING' --freshness=7d
```

Following the log as it happens is only in the beta track and needs two components, after which `gcloud beta run services logs tail dot-tracker --region=$REGION` works.

```sh
gcloud components install beta log-streaming
```

The Cloud Console shows the same logs on the service's Logs tab under Cloud Run.

Every start logs five warnings that are expected in a native image. Four come from Flyway, saying it's unable to scan `/db/migration` because of an unsupported protocol, `resource`. Flyway's own scanner can't read files inside a native image, and Spring Boot hands it the migrations another way, so the lines after them still show the migrations validated. The fifth comes from Micrometer, saying GC notifications won't be available, since a native image has no garbage collector beans to watch.

## Checking a native image locally

The tests run on the JVM, so a hint a native image is missing only shows when the image runs. A change that keeps something new in the session, adds a library or reaches a class by reflection is worth checking this way before it ships. On an Apple silicon Mac, build the image for arm64, which runs natively and takes a few minutes, and run it against the Postgres in `compose.yaml`. The compose network is named after the folder the repository is in, so it's `dot-tracker_default` for a folder named `dot-tracker`.

```sh
./gradlew bootBuildImage --imagePlatform=linux/arm64 --imageName=dot-tracker-native:arm64
docker compose up -d postgres
docker run --rm --name dot-tracker-native --network dot-tracker_default -p 8080:8080 --cpus=1 --memory=1g \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://postgres:5432/dottracker \
  -e SPRING_DATASOURCE_USERNAME=dottracker -e SPRING_DATASOURCE_PASSWORD=dottracker \
  -e GOOGLE_CLIENT_ID=dummy -e GOOGLE_CLIENT_SECRET=dummy -e DOT_TRACKER_ADMIN_EMAILS=admin@example.com \
  dot-tracker-native:arm64
```

Nobody can sign in with a made-up Google client, but http://localhost:8080/oauth2/authorization/google still stores Google's authorization request in the session and redirects to Google, which shows the session works. A missing hint shows in the log as an error naming the type, such as a `MissingReflectionRegistrationError` or a `SerializationConstructorAccessor class not found`. What the session holds goes in `SessionRuntimeHints`, and anything else in a registrar like `PersistenceRuntimeHints`. Then `docker compose down` stops Postgres.

## Costs

The database is nearly all of the bill, at about $7.70 a month for the shared db-f1-micro instance and $1.70 for its 10 GB of SSD, whichever apps use it. Cloud Run, logging and Artifact Registry stay in or near their free tiers for a small group. The repository is public, so GitHub Actions costs nothing, and a deploy takes about 6.5 minutes, nearly all of it the build.

Scaling to zero means the first visit after a quiet spell waits about 3 to 4.5 seconds for an instance to start. Keeping one instance running removes that wait for roughly $13 more a month at 1 GiB. The setting belongs to Terraform.

## Signing in with Google locally

`./gradlew bootRun` runs the app on port 8080 against the Postgres in `compose.yaml`, with real Google sign-in through an OAuth client whose redirect URIs include `http://localhost:8080/login/oauth2/code/google`. It reads the client from a git-ignored `.env` at the repository root, with one `NAME=value` per line and no quotes.

```
GOOGLE_CLIENT_ID=<client ID>
GOOGLE_CLIENT_SECRET=<client secret>
DOT_TRACKER_ADMIN_EMAILS=<your email>
```

Both client values can be read back from Secret Manager.

```sh
gcloud secrets versions access latest --secret=dot-tracker-google-client-id
gcloud secrets versions access latest --secret=dot-tracker-google-client-secret
```

Then run `./gradlew bootRun` and open http://localhost:8080 in Chrome. Outside the demo profile the session cookie is `Secure`, and Chrome keeps a `Secure` cookie on `http://localhost`, where some browsers don't.
