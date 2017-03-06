**Table of Contents**

* [The Visual Studio Code Debugger](#the-visual-studio-code-debugger)
* [Debugging functions](#debugging-functions)
* [Additional Visual Studio Code reading](#additional-visual-studio-code-reading)

## The Visual Studio Code Debugger

One of the key features of Visual Studio Code is its great debugging support. VS Code's built-in debugger helps accelerate your edit, compile and debug loop.

## Debugging functions in `childprocess` isolation mode

Each deployed function has its own worker processe, separate from the main Emulator process. This is more secure and safer for the Emulator and simulates production, but it means there's a different debugger running for each deployed function.

1. Open Visual Studio Code in your project folder.

1. Create a new launch configuration (in the `launch.json` file) for your project:

        {
          "version": "0.2.0",
          "configurations": [
            {
              "name": "Debug Function",
              "type": "node2",
              "request": "attach",
              "port": 9229
            }
          ]
        }

    Be sure to set `type` to `node2`.

1. Open the file that you want to debug and set a breakpoint by clicking to the left of the line number of the line where you want to set the breakpoint.

1. Enable debugging:

        functions config set inspect true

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

1. In Visual Studio Code, go to the Debug View and select your "Debug Function" launch configuration.
1. Click the green arrow button to start debugging.
1. Call your function again to debug, seen below:

    ![VSCode Debugging 3](https://github.com/GoogleCloudPlatform/cloud-functions-emulator/blob/master/docs/images/debugging-vscode-3.png)

1. Click the red "Disconnect" button when you're to stop debugging the function's worker process.

## Additional Visual Studio Code reading

* https://code.visualstudio.com/Docs/editor/debugging
* https://code.visualstudio.com/docs/editor/node-debugging#_experimental-nodejs-debugger-node2