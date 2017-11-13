### Emulator failed to install

The Emulator needs Node.js v6.11.1 or newer. It also has a dependency on `grpc` which has native bindings, so your system needs to be able to install packages with native bindings.

Try this:

1.  `npm uninstall -g @google-cloud/functions-emulator`
1.  `npm cache clean`
1.  `node -v` (verify this outputs v6.11.1 or newer)
1.  `npm install -g @google-cloud/functions-emulator`

If you're using the Emulator via Firebase Tools, then you'll want to do:

1.  `npm uninstall -g @google-cloud/functions-emulator`
1.  `npm uninstall -g firebase-tools`
1.  `npm cache clean`
1.  `node -v` (verify this outputs v6.11.1 or newer)
1.  `npm install -g firebase-tools` (this will re-install the Emulator)

### Emulator failed to start

The Emulator may fail to start for several reasons:

1.  The Emulator is already running.
1.  A port needed by the Emulator is already in use.
1.  You're using an unsupported version of Node.js.
1.  You're attempting to run the Emulator using a version of Node.js that is _different_ than the version of Node.js that you used to install the Emulator. **They must be the same**.

If you're using NVM and doing a bunch of switching back and forth on your Node.js version, then you may run into issues starting the Emulator.

The `grpc` dependency with native bindings is finicky. Wiping any trace of the Emulator from your system and re-installing often fixes the issue:

1.  `npm uninstall -g @google-cloud/functions-emulator`
1.  `npm cache clean`
1.  `node -v` (verify this outputs v6.11.1 or newer)
1.  `npm install -g @google-cloud/functions-emulator`

### Function failed to deploy

1.  Make sure the Emulator is running:

        functions status

1.  Make sure your function's JavaScript code does not have any parse or runtime errors.
1.  Check the Emulator's logs:

        functions logs read

### Getting more detailed logs

1.  `functions config set verbose true`
1.  `functions restart`
1.  Do stuff (deploy/call a function)
1.  `functions logs read`

### "functions" command is already taken in your shell

Use `functions-emulator` instead.