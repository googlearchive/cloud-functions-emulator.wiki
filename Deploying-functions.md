**Table of Contents**
* [Deploying HTTP functions](#deploying-http-functions)
* [Deploying background functions](#deploying-background-functions)
* [Common deployment options](#common-deployment-options)

## Deploying HTTP functions

They Emulator CLI's `deploy` commands mirrors that of the Cloud SDK. To deploy an HTTP function to the production Google Cloud Functions service you might do this:

    cd /path/to/your/module
    gcloud alpha functions deploy helloWorld --trigger-http --stage-bucket=my-stage-bucket

With the Emulator it's even easier:

    cd /path/to/your/module
    functions deploy helloWorld --trigger-http

While the Emulator _can_ stage your code to a Google Cloud Storage bucket during local deployment, it's unnecessary.

To get the full list of deployment options run:

    functions deploy --help

## Deploying background functions

Background functions are categorized by their event trigger type. Run the following to see types of event triggers are available:

    functions event-types list

Deploying a background function takes a few extra arguments. Here are some examples:

### Cloud Storage Bucket Trigger

    functions deploy helloWorld --trigger-provider=cloud.storage --trigger-event=object.change --trigger-resource=my-trigger-bucket

A shortcut would be just:

    functions deploy helloWorld --trigger-bucket=my-trigger-bucket

### Cloud Pub/Sub Topic Trigger

    functions deploy helloWorld --trigger-provider=cloud.pubsub --trigger-event=topic.publish --trigger-resource=my-trigger-topic

A shortcut would be just:

    functions deploy helloWorld --trigger-topic=my-trigger-topic

## Common deployment options

## --local-path

If your current working directory is not the directory where your code resides, then you can use the `--local-path` option to specify the path to the code that should be deployed, for example:

    functions deploy helloWorld --trigger-http --local-path=/path/to/helloworld/
