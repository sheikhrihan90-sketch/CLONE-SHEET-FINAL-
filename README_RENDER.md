# RIHAN GLORY — Render Blueprint

This repository includes a Render Blueprint (`render.yaml`).

## Deploy
1. Push the contents of this folder to the root of a GitHub repository.
2. In Render, choose **New + → Blueprint** (not Web Service).
3. Connect the GitHub repository and approve the Blueprint.
4. Render reads `render.yaml`, installs `requirements.txt`, and starts `python app.py`.
5. Set the prompted `ADMIN_PASSWORD` environment variable before applying the Blueprint.

The app binds to `0.0.0.0` and reads Render's `PORT` environment variable.

`blackboxprotobuf` was removed from requirements because its pinned dependency
`protobuf==3.10.0` conflicts with the project's `protobuf>=7.35.1` requirement.
The application source does not import `blackboxprotobuf`.

Note: Render Free services can sleep when idle. Local JSON files are not durable
across all redeploys/restarts on ephemeral storage; use a persistent data store
if you need durable account/session data.
