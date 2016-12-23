**Table of Contents**
* [Introduction](#introduction)
* [Deploying HTTP functions](#deploying-http-functions)
* [Deploying Background functions](#deploying-background-functions)
* [Common deployment options](#common-deployment-options)

## Introduction

They Emulator CLI's `deploy` commands mirrors that of the Cloud SDK. To deploy an HTTP function to the production Google Cloud Functions service you might do this:

    cd /path/to/your/module
    gcloud alpha functions deploy helloWorld --trigger-http --stage-bucket=my-stage-bucket

With the Emulator it's even easier:

    cd /path/to/your/module
    functions deploy helloWorld --trigger-http

While the Emulator _can_ stage your code to a Google Cloud Storage bucket during local deployment, it's unnecessary.

To get the full list of deployment options run:

    functions deploy --help

## Deploying HTTP functions

TODO

## Deploying Background functions

TODO

## Common deployment options

TODO
