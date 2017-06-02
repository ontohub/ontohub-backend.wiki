# Architecture Diagram
![architecture](https://cloud.githubusercontent.com/assets/339751/26712974/3e3fb33e-476a-11e7-97f3-a0c150b4c7c7.png)

# Details

## Hets-RabbitMQ-Wrapper

The Hets-RabbitMQ-Wrapper
We split this component into two applications:
One application listens to a specific queue of RabbitMQ, sends commands to Hets and writes the output into a file.
The second application is a HTTP server that serves this file to the Ontohub component (Hets-Ontohub-Adapter) that parses the Hets output.
A timeout should be specified for files that were stored but never retrieved and delete the file after the timeout.

## OMS Indexer

This component requests the output of Hets at the HTTP server component and parses it.
It creates the index for the search engine Elasticsearch.

## Ontohub-Backend

The main service that serves the data for the frontend and other clients via the JSON API.

## Ontohub-Frontend

The Web UI for the end user.

## Ontohub-Models

Models for SQL databases according to the active record pattern.
These are shared between the Ontohub-Backend and the Hets-Ontohub-Adapter.

## Ontohub-Git-Shell

Used for pulling and pushing of/to git repositories of Ontohub.
Manages authorization.