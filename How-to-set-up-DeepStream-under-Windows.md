There are four ways to install the DeepStream server under Windows:

1. In Ubuntu Bash
2. Install via NPM install
3. As a Docker image
4. Using a Windows binary (after [this issue](https://github.com/deepstreamIO/deepstream.io/issues/893)) has been fixed

I couldn't use the last option. The Docker way is described on [DeepStream homepage](https://deepstreamhub.com/open-source/install/docker-image/). Options 1 and 2 are described in detail below.

# Installing DeepStream in Ubuntu Bash

## Step 1: Enable Ubuntu Bash on your Windows machine

Read Microsoft [docs](https://docs.microsoft.com/en-us/windows/wsl/install-win10) as a starting point. Install Ubuntu Bash and open it.

## Step 2: Install DeepStream in Ubuntu Bash

Follow the instructions [here](https://deepstreamhub.com/open-source/install/ubuntu/).

## Step 3: Configure authentication

Make sure that authentication is enabled (the `/etc/deepstream/config.yml` file contains the section below).

    auth:
      type: file
      options:
        path: ./users.yml # Path to the user file. Can be json, js or yml
        hash: 'md5' # the name of a HMAC digest algorithm
        iterations: 100 # the number of times the algorithm should be applied
        keyLength: 32 # the length of the resulting key


# Installing DeepStream via NPM

I assume that NPM is installed on your machine.

## Step 1: Download DeepStream source

Download one of the source archives from the [Releases](https://github.com/deepstreamIO/deepstream.io/releases) page.

## Step 2: Install DeepStream

Create a new directory (e. g. `npmInst`) and run `npm install deepstream.io` there (as explained in the [official documentation](https://deepstreamhub.com/open-source/install/npm/)).

## Step 3: Copy config files

Create a directory `npmInst/config`. Extract the source archive you downloaded in step 1 and put the contents of the `conf` directory there. At thend, the `npmInst/config` directory should contain 3 files:

1. `config.yml`
1. `permissions.yml`
1. `users.yml`

## Step 4: Create a startup script

Create a file `npmInst/start.js` and put the following code into it:

    const DeepstreamServer = require('deepstream.io')
    const C = DeepstreamServer.constants
    const server = new DeepstreamServer("C:/usr/dp/ref/2018_04_24_deepStream/npmInst/conf/config.yml")
    server.start()

Replace `C:/usr/dp/ref/2018_04_24_deepStream/npmInst/conf/config.yml` by the location of your config file (from step 3).

## Step 5: Launch the server

Run `node start.js` inside `npmInst` directory.