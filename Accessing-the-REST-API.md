**Table of Contents**

* [The Emulator's REST API](#the-emulators-rest-api)
* [Creating a client](#creating-a-client)
* [Making a request](#making-a-request)

## The Emulator's REST API

The Emulator implements the Google Cloud Functions REST API as defined in https://cloudfunctions.googleapis.com/$discovery/rest?version=v1beta2.

When the Emulator starts, it's REST API listens on the host and port as configured in the `restHost` and `restPort` settings, which default to `localhost` and `8008`, respectively. You can see the hostname on which the Emulator's REST API is listening by running:

    functions status

which should print an entry like this:

    ├────────────────┼───────────────────────────┤
    │ Rest Service   │ http://localhost:8008/    │
    ├────────────────┼───────────────────────────┤

## Creating a client

TODO

## Making a request

TODO