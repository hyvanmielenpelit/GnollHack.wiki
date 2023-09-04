## 1. Clone Repository
### Using Visual Studio 2022

1. Open Visual Studio 2022.
2. Use **Clone Repository** to clone `https://github.com/mono/SkiaSharp.git`. You can clone the repository to `C:\repos\mono\SkiaSharp`.
3. Open `C:\repos\mono\SkiaSharp` (SkiaSharp root directory) in PowerShell.
4. Run `git submodule update --init --recursive` (in the root directory).

### Using GitHub Desktop

1. Download and install **GitHub Desktop** app from https://desktop.github.com/.
2. Start the app.
3. Use **Clone a repository from the Internet...** to clone `https://github.com/mono/SkiaSharp.git` to `C:\repos\mono\SkiaSharp`.

This will also download git submodules.

## 2. Install Tools
### 2.1 Install dotnet cake

1. Open PowerShell.
2. Run `dotnet tool install -g cake.tool`

### 2.2 Install Python 3

1. Open PowerShell.
2. Type `python3`.
3. Install **python3** from Microsoft Store. (Do not download it from the Internet.)

### 2.3. Install Tizen

1. Open Visual Studio.
2. Open Manage Extensions...
3. Install **Visual Studio Tools for Tizen**.
4. Go to **Tools → Tizen → Tizen Package Manager.
5. Install **Tizen Package Manager**.
6. Open **Tizen Package Manager**.
7. Install the **7.0 Mobile** package.

## 3. Build Native Assets

1. Open PowerShell.
2. Go to the `native\android` folder in the SkiaSharp repository.
3. Run `dotnet cake`.
4. This will build native android assets — **libSkiaSharp.so** and **libHarfBuzz.so** — to the `output\native\android\{abi}\` folders.

## 4. Build Managed Code (C#)

1. Open PowerShell.
2. Go to the `source` folder in the SkiaSharp repository.
3. Run `dotnet build`.
4. This will build SkiaSharp C# DLLs to various `bin` folders.
