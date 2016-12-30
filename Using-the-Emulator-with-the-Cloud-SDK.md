**Table of Contents**

* [Configuring the SDK to use the Emulator](#configuring-the-sdk-to-use-the-emulator)
* [Listing locally deployed functions](#listing-locally-deployed-functions)
* [Describing a locally deployed function](#describing-a-locally-deployed-function)
* [Calling locally deployed functions](#calling-locally-deployed-functions)
* [Deleting a locally deployed function](#deleting-a-locally-deployed-function)
* [Cloud SDK commands that don't work with the Emulator](#cloud-sdk-commands-that-dont-work-with-the-emulator)

## Configuration the SDK to use the Emulator

View your current SDK configuration:

    gcloud config list

you'll probably see something like this:

    Your active configuration is: [default]

    [compute]
    region = us-central1
    zone = us-central1-c
    [core]
    account = YOUR_EMAIL@gmail.com
    project = YOUR_PROJECT_ID

You probably want your default Cloud SDK configuration to talk the production Google Cloud Functions service, so we'll make a new configuration that will talk to the Emulator:

    gcloud config configurations create emulator

In your new configuration, copy over some of the values from your default config:

    gcloud config set compute/region us-central1
    gcloud config set account YOUR_EMAIL@gmail.com
    gcloud config set project YOUR_PROJECT_ID

Now tell the new configuration to talk to the Emulator instead of the production Cloud Functions service. This involves setting `api_endpoint_overrides/cloudfunctions` to the hostname of the Emulator's REST service:

    gcloud config set api_endpoint_overrides/cloudfunctions http://localhost:8008/

You can verify the hostname of the Emulator's REST service with:

    functions status

which should print an entry like this:

    ├────────────────┼───────────────────────────┤
    │ Rest Service   │ http://localhost:8008/    │
    ├────────────────┼───────────────────────────┤

You can switch back to your default Cloud SDK configuration at any time:

    gcloud config configurations activate default

## Listing locally deployed functions

    gcloud alpha functions list

## Describing a locally deployed function

    gcloud alpha functions describe helloWorld

## Calling locally deployed functions

    gcloud alpha functions call helloWorld --data='{"type":"pizza"}'

## Deleting a locally deployed function

    gcloud alpha functions delete helloWorld

## Cloud SDK commands that don't work with the Emulator

The following Cloud SDK commands don't work with the Emulator:

* `gcloud alpha functions logs read` - The Cloud SDK only knows how to read logs in the Cloud, not the local logs.
* `gcloud alpha functions deploy` - Currently, the Emulator doesn't support downloading the staged code uploaded by the SDK during deployment.