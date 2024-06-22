## Another Process Locking a File or Folder Error (During Build or Deployment)

- Find out which process is interfering with the build process with **Process Explorer**, using these instructions: https://superuser.com/a/399660/2026464
- In **Task Manager**, kill the interfering process.

## Building Builds All Platforms And Is Therefore Slow

Try building on the command line:

### Build Project Only
`dotnet build .\GnollHackM.csproj -f:net9.0-windows10.0.19041.0 -c:Debug --no-incremental`

### Build Solution
`dotnet build .\GnollHackM.sln -f:net9.0-windows10.0.19041.0 -c:Debug --no-incremental`

### Parameters
- `-f` defines the target framework you are building for.
- `-c` defines the build configuration.
- `--no-incremental` defines that it is rebuilding. You can omit this, if you want incremental building, which can be faster.