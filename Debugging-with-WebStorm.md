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

## Debugging functions

Each deployed function has its own worker process, separate from the main
Emulator process. This is more secure and safer for the Emulator and simulates
production, but it means there's a different debugger running for each deployed
function.

For more information on the standard Node.js Debugger, see
[Node.js Debugger][debugger].

1. Open WebStorm in your project folder.

1. Create a new Run/Debug Configuration:

    ![WebStorm Debugging 1][img_1]

    Select "Node.js Remote Debug" for the new configuration:

    ![WebStorm Debugging 2][img_2]

    Name the configuration "Debug Function" and click "OK" to save it:

    ![WebStorm Debugging 3][img_3]

1.  Open the file that you want to debug and set a breakpoint by clicking to the
    left of the line number of the line where you want to set the breakpoint.

1.  Deploy the function you want to debug, e.g.:

        functions deploy helloWorld --trigger-http

    See [[Deploying functions|Deploying functions]].

1.  To debug a function using the standard Node.js debugger, run the following:

        functions debug helloWorld

    You should see something like the following printed to the console:

        Debugger for helloWorld listening on port 5858.

    You can also configure the Debugger's port and/or force the function to
    pause execution until you attach to the Debugger. Run
    `functions debug --help` for details.

1.  In WebStorm, run the "Debug Function" configuration that you created earlier
    to attach to the debugger.
1.  [[Call your function|Calling functions]] to start debugging it, seen
    below:

    ![WebStorm Debugging 6][img_6]

1.  WebStorm will disconnect from the debugger automatically when the function
    worker process shuts down, or you can click the red "Stop process" button to
    disconnect.

1.  To take your function out of debug mode, run the following:

        functions reset helloWorld

    or to restart the function and keep its debugging settings, run the
    following:

        functions reset helloWorld --keep

     Run `functions debug --help` for details.

## Additional WebStorm reading

* https://www.jetbrains.com/help/webstorm/2016.3/debugging.html
* https://www.jetbrains.com/help/webstorm/2016.3/running-and-debugging-node-js.html#debugLocal

[debugger]: https://nodejs.org/api/debugger.html#debugger_advanced_usage
[img_1]: https://github.com/GoogleCloudPlatform/cloud-functions-emulator/blob/master/docs/images/debugging-webstorm-1.png
[img_2]: https://github.com/GoogleCloudPlatform/cloud-functions-emulator/blob/master/docs/images/debugging-webstorm-2.png
[img_3]: https://github.com/GoogleCloudPlatform/cloud-functions-emulator/blob/master/docs/images/debugging-webstorm-3.png
[img_6]: https://github.com/GoogleCloudPlatform/cloud-functions-emulator/blob/master/docs/images/debugging-webstorm-6.png
