To install Windows Subsystem for Linux and reequired programs, please do the following:

1. [Install WSL](https://docs.microsoft.com/en-us/windows/wsl/install)
2. Start WSL from the start menu.
3. Install **dos2unix** by `sudo apt install dos2unix`.
4. Install **GNU build tools** by `sudo apt-get install build-essential`.
5. Install **Bison** by `sudo apt-get install -y bison`.
6. Install **Flex** by `sudo apt-get install -y flex`.
7. Update by `sudo apt-get update`.
8. Upgrade by `sudo apt-get updgrade`. 

We recommend using WSL 1 over WSL 2, since it requires less configuration.

Please write down your **WSL user name** and **password**. You will need them later.