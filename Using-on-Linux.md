
Using Ubuntu 24.10 on amd64:

First I run `sudo apt dist-upgrade`

* I followed the instructions of https://docs.divvi.xyz/mobile-framework/divvi-mobile/getting-started
  * I followed "Expo's interactive setup guide" chossing "Android Device", "Development build", disabled "Build with Expo Application Services (EAS)"  and Linux.
    * I followed the "instructions from the Watchman documentation" <https://facebook.github.io/watchman/docs/install#linux> but since I couldn't find .deb binaries for the latest release I followed instructions to use homebrew:
      * I run the script as shown at https://brew.sh/ and did the instruction presented to add to .bashrc
       
        $ brew update
        $ brew install watchman

        $ watchman version
        version: 2025.02.17.00

    * To install OpenJDK from Ubuntu packages I run

      $ sudo apt install openjdk-23-jdk
      $ javac --version
      javac 23.0.2

    * To install Android Studio I downloaded the most recent binaries for Linux from https://developer.android.com/studio?hl=es-419 unzipped them and moved them to `/usr/local/`


