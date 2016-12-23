## Install with NPM

    npm install -g @google-cloud/functions-emulator

Adds the `functions` command (and it's alias `functions-emulator`) to your PATH.

## Install with Yarn

    yarn global add @google-cloud/functions-emulator

Adds the `functions` command (and it's alias `functions-emulator`) to your PATH.

## Download

### Git

    git clone https://github.com/GoogleCloudPlatform/cloud-functions-emulator

### Zip

    wget https://github.com/GoogleCloudPlatform/cloud-functions-emulator/archive/master.zip

### Tarball

    wget https://github.com/GoogleCloudPlatform/cloud-functions-emulator/archive/master.tar.gz

Once you've got a `cloud-functions-emulator` directory, you need to install dependencies:

NPM:

    cd cloud-functions-emulator
    npm install --production

Yarn:

    cd cloud-functions-emulator
    yarn --production

The binaries are available at:

* `bin/functions` - The CLI, you could symlink this into `/usr/local/bin` or something
* `bin/emulator` - The Emulator service
* `bin/supervisor` - The Supervisor service