# Interaction with DataLad

One of the Docker containers is responsible for the DataLad integration.

A cron job runs every minute pulling from https://github.com/Public-nEUro/DataCatalogue.git

This interface is then exposed via the webserver.
