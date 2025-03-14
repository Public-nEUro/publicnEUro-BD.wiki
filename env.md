# How is it deployed?

## Local

To run the system locally, go to the `env/local` folder and run

`docker compose up`

Then open a browser and go to

`https://localhost:8443/`

## Test

To deploy to the test environment, run

`./env/test/deploy.sh`

This will transfer the files to the server and then rebuild all the test Docker containers.

## Production

Similarly to deploy to the production environment, run:

`./env/prod/deploy.sh`

And just like with the test environment this will transfer the files to the server and then rebuild all the production Docker containers.
