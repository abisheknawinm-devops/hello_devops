# hello-devops

Jenkins pipeline that tests, builds and deploys a static page with Docker.

## Requirements
Jenkins and Docker installed; the Jenkins user can run `docker`.

## Setup
1. Push these files to a GitHub repo (branch `main`).
2. Jenkins: New Item > Pipeline > Pipeline script from SCM > Git. Add the repo URL, branch `*/main`, and a credentials ID if private.
3. Click Build Now.
4. Open http://<server-ip>:8090 (on EC2, allow port 8090, ideally from your IP only).

## Test auto-deploy
Change `v1` to `v2` in index.html and push. Jenkins polls about every 2 minutes.
