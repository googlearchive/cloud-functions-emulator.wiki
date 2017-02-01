**Table of Contents**

* [The WebStorm Debugger](#the-webstorm-debugger)
* [Debugging functions in `childprocess` isolation mode](#debugging-functions-in-childprocess-isolation-mode)
* [Debugging functions in `inprocess` isolation mode](#debugging-functions-in-inprocess-isolation-mode)
* [Additional WebStorm reading](#additional-webstorm-reading)

## The WebStorm Debugger

WebStorm provides a full range of facilities for debugging your source code:

* Breakpoints in HTML, and JavaScript.
* Customizable breakpoint properties: conditions, pass count, etc.
* Frames, variables, and watches views in the debugger UI.
* Runtime evaluation of expressions.

## Debugging functions in `childprocess` isolation mode

In `childprocess` isolation mode, functions are invoked in their own processes, separate from the main Emulator process. This is more secure and safer for the Emulator, but it means a debugger must be started and shutdown for every function invocation.

1. Open WebStorm in your project folder.

1. Create a new Run/Debug Configuration:

    ![WebStorm Debugging 1](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/blob/master/docs/images/debugging-webstorm-1.png)

    Select "Node.js Remote Debug" for the new configuration:

    ![WebStorm Debugging 2](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/blob/master/docs/images/debugging-webstorm-2.png)

    Name the configuration "Debug Function" and click "OK" to save it:

    ![WebStorm Debugging 3](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/blob/master/docs/images/debugging-webstorm-3.png)

1. Open the file that you want to debug and set a breakpoint by clicking to the left of the line number of the line where you want to set the breakpoint.

1. Switch to `childprocess` isolation mode.

        functions config set isolation childprocess

1. Enable debugging:

        functions config set debug true

1. Restart the Emulator:

        functions restart

    You should see something like the following printed to the console:

        Debug mode is enabled for the Supervisor. During function execution the debugger will listen on port 5858.

1. [Deploy your function](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/wiki/Deploying-functions), if you haven't already.
1. [Call your function](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/wiki/Calling-functions).

    You should see something like the following printed to the console:
    
        Function execution paused. Connect to the debugger on port 5858 (e.g. using the "node" launch type in VSCode).

1. In WebStorm, run the "Debug Function" configuration that you created earlier.
1. Script execution will be paused on the first line of the Emulator's `worker.js` file, seen below:

    ![WebStorm Debugging 4](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/blob/master/docs/images/debugging-webstorm-4.png)

1. At this point your function code has not yet been loaded into the worker.

    Click "Resume Program" once to load your function into the debugger prior to invoking your function. The script will pause again right before the line that would invoke your function, seen below.

    ![WebStorm Debugging 5](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/blob/master/docs/images/debugging-webstorm-5.png)

1. Click "Resume Program" again to invoke your function and move the debugger into your code, seen below:

    ![WebStorm Debugging 6](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/blob/master/docs/images/debugging-webstorm-6.png)

1. WebStorm will disconnect from the debugger automatically when your function finished executing.

## Debugging functions in `inprocess` isolation mode

In `inprocess` isolation mode, functions are invoked within the main Emulator process, which is possibly dangerous to the Emulator, but allows a single debugger instance to handle multiple function invocations.

1. Open WebStorm in your project folder.

1. Create a new Run/Debug Configuration:

    ![WebStorm Debugging 1](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/blob/master/docs/images/debugging-webstorm-1.png)

    Select "Node.js Remote Debug" for the new configuration:

    ![WebStorm Debugging 2](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/blob/master/docs/images/debugging-webstorm-2.png)

    Name the configuration "Debug Function" and click "OK" to save it:

    ![WebStorm Debugging 3](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/blob/master/docs/images/debugging-webstorm-3.png)

1. Open the file that you want to debug and set a breakpoint by clicking to the left of the line number of the line where you want to set the breakpoint.

1. Switch to `inprocess` isolation mode.

        functions config set isolation inprocess

1. Enable debugging:

        functions config set inspect true

1. Restart the Emulator:

        functions restart

    You should see something like the following printed to the console:

        Connect to the debugger on port 5858 (e.g. using the "node" launch type in VSCode).

1. In WebStorm, run the "Debug Function" configuration that you created earlier to start debugging the Emulator and all function invocations.
1. [Deploy your function](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/wiki/Deploying-functions), if you haven't already.
1. [Call your function](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/wiki/Calling-functions).

    You should see something like the following printed to the console:
    
        Function execution paused. Connect to the debugger on port 5858 (e.g. using the "node" launch type in VSCode).

1. Script execution will be paused right before the line that would invoke your function, seen below.

    ![WebStorm Debugging 5](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/blob/master/docs/images/debugging-webstorm-5.png)

1. Click "Continue" to invoke your function and move the debugger into your code, seen below:

    ![WebStorm Debugging 6](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/blob/master/docs/images/debugging-webstorm-6.png)

    Note that you won't be able to invoke another function until the paused function finishes executing.

## Additional WebStorm reading

* https://www.jetbrains.com/help/webstorm/2016.3/debugging.html
* https://www.jetbrains.com/help/webstorm/2016.3/running-and-debugging-node-js.html#debugLocal
