**Table of Contents**

* [The Chrome DevTools Debugger](#the-chrome-devtools-debugger)
* [Debugging functions](#debugging-functions)
* [Additional Chrome DevTools reading](#additional-chrome-devtools-reading)

## The Chrome DevTools Debugger

The Chrome DevTools are a set of web authoring and debugging tools built into Google Chrome. As of Node.js v6.3.1 you can use the DevTools to debug and profile your Node.js code.

## Debugging functions

Each deployed function has its own worker processe, separate from the main Emulator process. This is more secure and safer for the Emulator and simulates production, but it means there's a different debugger running for each deployed function.

1. Enable debugging:

        functions config set inspect true

1. Restart the Emulator:

        functions restart

    You should see something like the following printed to the console:

        Inspect mode is enabled for the Supervisor. Check the logs for the workers' debugger ports.

1. [Deploy your function](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/wiki/Deploying-functions), if you haven't already.
1. [Call your function](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/wiki/Calling-functions) to have it's worker created.
1. [Check the logs](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/wiki/Viewing-logs) to see what port the debugger is listening on.
    
        Debugger (via --inspect) for /gcp-next-2017-agent/us-central1/helloPOST listening on port 9229.
        Debugger listening on port 9229.
        Warning: This is an experimental feature and could change at any time.
        To start debugging, open the following URL in Chrome:
            chrome-devtools://devtools/remote/serve_file/@60cd6e859b9f557d2312f5bf532f6aec5f284980/inspector.html?experiments=true&v8only=true&ws=localhost:9229/f836e979-c48f-4329-b2aa-81f31599a287

1. Open the printed `chrome-devtools` URI into a new tab in Chrome.
1. Call your function to load its code into the debugger.
1. Set breakpoints in your function code and call it again to debug.

## Additional Chrome DevTools reading

* https://nodejs.org/api/debugger.html#debugger_v8_inspector_integration_for_node_js
* https://medium.com/@paul_irish/debugging-node-js-nightlies-with-chrome-devtools-7c4a1b95ae27
* https://mattdesl.svbtle.com/debugging-nodejs-in-chrome-devtools
* https://blog.hospodarets.com/nodejs-debugging-in-chrome-devtools