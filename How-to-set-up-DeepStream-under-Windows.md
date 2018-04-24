There are four ways to install the DeepStream server under Windows:

1. In Ubuntu Bash
2. Install via NPM install
3. As a Docker image
4. Using a Windows binary (after [this issue](https://github.com/deepstreamIO/deepstream.io/issues/893) has been fixed

I couldn't use the last option. The Docker way is described on [DeepStream homepage](https://deepstreamhub.com/open-source/install/docker-image/).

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

TODO