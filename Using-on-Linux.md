
I followed all the instruction on my Ubuntu 24.10 on a Ryzen 5 4600G, 16GB in RAM and 100G in Disk available, and some of them also on a codespace of github of my fork of divvi-app-starter.

* First I run `sudo apt dist-upgrade`
* I followed the instructions of https://docs.divvi.xyz/mobile-framework/divvi-mobile/getting-started
  * I followed "Expo's interactive setup guide" chossing "Android Device", "Development build", disabled "Build with Expo Application Services (EAS)"  and Linux.
    * I followed the "instructions from the Watchman documentation" <https://facebook.github.io/watchman/docs/install#linux> but since I couldn't find .deb binaries for the latest release I followed instructions to use homebrew:
      * I run the script as shown at https://brew.sh/ and did the instruction presented to add to .bashrc
        ```sh
        $ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
        $ echo >> /home/codespace/.bashrc
        $ echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"' >> /home/codespace/.bashrc
        $ eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
        $ sudo apt-get install build-essential
        $ brew update
        $ brew install gcc
        $ brew install watchman
        $ watchman version
        version: 2025.02.17.00
        ```
    * To install OpenJDK from Ubuntu packages I run
      ```
      $ sudo apt install openjdk-23-jdk
      $ javac --version
      javac 23.0.2
      ```
    * To install Android Studio I downloaded the most recent binaries for Linux from https://developer.android.com/studio?hl=es-419 unzipped them and moved them to `/usr/local/`
      ```sh
      $ tar xvfz android-studio-2024.2.2.13-linux.tar.gz
      $ sudo mv android-studio /usr/local/
      $ /usr/local/android-studio/bin/studio
      ```
      After it completed installation I added to `~/.bashrc`:
      ```sh
      export ANDROID_HOME=/home/vtamara/Android/Sdk
      export PATH=$PATH:$ANDROID_HOME/emulator
      export PATH=$PATH:$ANDROID_HOME/platform-tools
      ```
      And run `source ~/.bashrc`
    * To activate KVM acceleration I followed https://help.ubuntu.com/community/KVM/Installation
      ```sh    
      $ sudo apt install cpu-checker
      $ kvm-ok
      INFO: /dev/kvm exists
      KVM acceleration can be used
      $ sudo apt-get install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils
      $ sudo adduser `id -un` libvirt
      $ sudo adduser `id -un` kvm
      $ sudo reboot
      ```
  * From the app directory I run `yarn android`, it launched the Android emulator --although I couldn't see the app.  



