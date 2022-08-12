## Add Cross Platform Connection to WSL

1. Open **Visual Studio → Tools → Options → Cross Platform → Connection Manager**
2. Add a new connection:
    - **Host Name:** localhost
    - **Port:** 22
    - **User Name:** [Your WSL User Name] *(This is the user name you created the WSL with.)*
    - **Password:** [Your WSL Password] *(This is the password you created the WSL with.)*
3. Click **Verify** to verify the connection. Please make sure that WSL and SSH are running when you do this.

## Set Up Visual Studio Linux Remote Debugger for Linux Projects

- Debugging settings are not saved in the project file.
- **Debugging → Program** must be set to: `$(RemoteProjectDir)/./tools/$(TargetFileName)`
- There is a bug with expanding the string, hence `/./` and also otherwise written out in detail, rather than using `$(TargetPath)`.

![image](https://user-images.githubusercontent.com/16661034/184308481-5dd0945f-1150-4e53-a1ee-e03131aa9c9e.png)

![image](https://user-images.githubusercontent.com/16661034/184308491-0f82001a-9b8e-413c-9993-6fc2a8222cfb.png)
