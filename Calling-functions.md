**Table of Contents**
* [Calling HTTP functions](#calling-http-functions)
* [Calling background functions](#calling-background-functions)

## Calling HTTP functions

They Emulator CLI's `call` commands mirrors that of the Cloud SDK. To call an HTTP function that's been deployed to the production Google Cloud Functions service you might do this:

    gcloud alpha functions call helloWorld

With the Emulator it's the same:

    functions call helloWorld

To get help on the `call` command run:

    functions call --help

## Calling background functions

TODO