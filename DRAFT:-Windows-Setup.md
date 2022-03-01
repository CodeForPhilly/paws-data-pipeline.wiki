# Windows Setup

This guide contains steps to run the app locally for Windows users.
​
### Configure git to handle line ending issues
- Before downloading the source code, run the following commands:
```
git config core.eol lf
git config core.autocrlf input
```
### Download the source code
- Navigate to local destination directory.
- Clone the repo - `> git clone https://github.com/CodeForPhilly/paws-data-pipeline`
​
### Confirm correct line endings
- The above `> git config` commands should configure git to change line endings from CRLF to LF in the `clone` process, but to avoid trouble, double check that the following files have LF line endings:
```
src/server/bin/startServer.sh
src/server/bin/export_secrets.sh
src/server/secrets_dict.py
```
See (_review 1) [here](https://github.com/carrollsa/carrollsa_public/blob/main/CRLFtoLF-VSC.gif) for how to check line endings and change them, if necessary, in VSC. 
​
### Run the Docker container
- Run the Docker Desktop client locally
- Navigate to `../paws-data-pipeline/src`
- Build the container (do this every time you make a change to the code): `> docker-compose build`
- Run the container: `> docker-compose up`

The client should now be accessible at `http://localhost:80`.

Note - Changes made to the image files require removing volumes and rebuilding the container:
- `> docker-compose down-v`
- `> docker-compose build`
- `> docker-compose up`
​
## Running the frontend
### Configure package.json
- Windows requires different syntax for setting environment variables. As a result, the `package.json` file must be changed.

In `/src/client/package`, change:
```
"scripts": {
    "start": "IS_LOCAL=false react-scripts start",
    "start:local": "IS_LOCAL=true react-scripts start",
    ...
}
```
to 
```
"scripts": {
  "start": "set IS_LOCAL=false && react-scripts start",
  "start:local": "set IS_LOCAL=true && react-scripts start",
  ...
}
```

### Run the local client
- Navigate to `../paws-data-pipeline/src/client`
- Install dependencies locally - `> npm install`
- Run the client - `> npm run start`

The client should now be accessible at `http://localhost:3000`.
​
### Accessing the Docker API from the local client
The Docker container should expose an endpoint that the local client can access. You can test this in a browser while the container is running by navigating to `http://localhost:5000/api/user/test`. If you do not see `"OK from User Test  @ ..."`, see [troubleshooting](https://github.com/CodeForPhilly/paws-data-pipeline/wiki/Troubleshooting#docker-api-unavailable).