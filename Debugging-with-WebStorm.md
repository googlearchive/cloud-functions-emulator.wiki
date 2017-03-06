**Table of Contents**

* [The WebStorm Debugger](#the-webstorm-debugger)
* [Debugging functions](#debugging-functions)
* [Additional WebStorm reading](#additional-webstorm-reading)

## The WebStorm Debugger

WebStorm provides a full range of facilities for debugging your source code:

* Breakpoints in HTML, and JavaScript.
* Customizable breakpoint properties: conditions, pass count, etc.
* Frames, variables, and watches views in the debugger UI.
* Runtime evaluation of expressions.

## Debugging functions in `childprocess` isolation mode

Each deployed function has its own worker processe, separate from the main Emulator process. This is more secure and safer for the Emulator and simulates production, but it means there's a different debugger running for each deployed function.

1. Open WebStorm in your project folder.

1. Create a new Run/Debug Configuration:

    ![WebStorm Debugging 1](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/blob/master/docs/images/debugging-webstorm-1.png)

    Select "Node.js Remote Debug" for the new configuration:

    ![WebStorm Debugging 2](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/blob/master/docs/images/debugging-webstorm-2.png)

    Name the configuration "Debug Function" and click "OK" to save it:

    ![WebStorm Debugging 3](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/blob/master/docs/images/debugging-webstorm-3.png)

1. Open the file that you want to debug and set a breakpoint by clicking to the left of the line number of the line where you want to set the breakpoint.

1. Enable debugging:

        functions config set debug true

1. Restart the Emulator:

        functions restart

    You should see something like the following printed to the console:

        Inspect mode is enabled for the Supervisor. Check the logs for the workers' debugger ports.

1. [Deploy your function](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/wiki/Deploying-functions), if you haven't already.
1. [Call your function](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/wiki/Calling-functions) to have it's worker created.
1. [Check the logs](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/wiki/Viewing-logs) to see what port the debugger is listening on.
    
        Debugger (via --inspect) for /YOUR_PROJECT_ID/us-central1/helloPOST listening on port 9229.
        Debugger listening on port 9229.
        Warning: This is an experimental feature and could change at any time.
        To start debugging, open the following URL in Chrome:
            chrome-devtools://devtools/remote/serve_file/@60cd6e859b9f557d2312f5bf532f6aec5f284980/inspector.html?experiments=true&v8only=true&ws=localhost:9229/f836e979-c48f-4329-b2aa-81f31599a287

1. In WebStorm, run the "Debug Function" configuration that you created earlier to attach to the debugger.
1. Call your function again to debug, seen below:

    ![WebStorm Debugging 6](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/blob/master/docs/images/debugging-webstorm-6.png)

1. WebStorm will disconnect from the debugger automatically when the function worker process shuts down.

## Additional WebStorm reading

* https://www.jetbrains.com/help/webstorm/2016.3/debugging.html
* https://www.jetbrains.com/help/webstorm/2016.3/running-and-debugging-node-js.html#debugLocal
