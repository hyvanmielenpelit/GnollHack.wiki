## Add Cross Platform Connection to WSL

1. Open **Visual Studio → Tools → Options → Cross Platform → Connection Manager**
2. Add a new connection:
    - **Host Name:** localhost
    - **Port:** 22
    - **User Name:** [Your WSL User Name] *(This is the user name you created the WSL with.)*
    - **Password:** [Your WSL Password] *(This is the password you created the WSL with.)*
3. Click **Verify** to verify the connection. Please make sure that WSL and SSH are running when you do this.

Note that WSL can accept this connection,  SSH in WSL must be configured to allow password authentication. 

## Set Up Visual Studio Linux Remote Debugger for Linux Projects

- Debugging settings are not saved in the project file.
- **Debugging → Program** must be set to: `$(RemoteProjectDir)/./tools/$(TargetFileName)`
- There is a bug with expanding the string, hence `/./` and also otherwise written out in detail, rather than using `$(TargetPath)`.

![image](https://user-images.githubusercontent.com/16661034/184308584-d900f5d5-3ebd-4322-9a23-b8adbb658d86.png)

![image](https://user-images.githubusercontent.com/16661034/184308608-da3c1aa5-d090-42c2-99e7-402ab3add735.png)

## (OPTIONAL) Installing VS Code on WSL (for Remote Debugging on WSL)

### 1. Install [Visual Studio Code](https://code.visualstudio.com/) on Windows.

### 2. In WSL

Type `code` in WSL to install vscode server in Ubuntu.

### 3. In Windows VS Code

1. Install Remote – WSL Extension.
2. Install C/C++ Extension (for Debugging) for your user
3. Open remote GnollHack folder on WSL side
4. Start Debug should work if GnollHack is compiled
5. Close VS Code

### 4. In WSL (open in Windows by typing wsl, if not already open)

Set root password in WSL by

1. `sudo –i`
2. `passwd`

### 5. In Windows Command Prompt

Change default user to root by typing `ubuntu2004 config --default-user root`.

### 6. In Windows VS Code

1. Open VS Code
2. Open GnollHack remote location in WSL (opens automatically due to step 4, or if not, open from green toolbar box in left bottom corner):

    ![image](https://user-images.githubusercontent.com/16661034/184309614-780605a1-1ddd-417b-8b47-306af9735dd1.png)

3. This should install vs code server for root
4. Install C/C++ Extension (for Debugging in VS Code) for root. The end result in Extensions window:

    ![image](https://user-images.githubusercontent.com/16661034/184309762-08405f76-d200-4405-bb80-f12c01bd0733.png)
