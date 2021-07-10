This project is still in progress so things can change until we have a stable version.

# Deploying the frontend

You can deploy the frontend by simply merging code into the main branch. GH Actions will take care of the rest for you. But if you really want to deploy manually, you can

* `cd client` to navigate to the client folder
* Set environment variables with `export PUBLIC_URL=$public_url` and `export REACT_APP_BASE_URL=$base_url`
* Install and package with `yarn install && yarn build`
* Deploy with `aws s3 cp build s3://BUCKET-NAME --recursive`

## TODO

Once domains are all set, we can creante an `.env` file with the variables in it.

# Deploying the backend

The backend application currently live in an EC2 instance and it's being deployed manually.
