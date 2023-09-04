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

## 2. Build Native Assets

1. Open PowerShell.
2. Go to the `native\android` folder in the SkiaSharp repository.
3. Run `dotnet cake`.
4. This will build native android assets — **libSkiaSharp.so** and **libHarfBuzz.so** — to the `output\native\android\{abi}\` folders.

## 3. Build Managed Code (C#)

1. Open PowerShell.
2. Go to the `source` folder in the SkiaSharp repository.
3. Run `dotnet build`.
4. This will build SkiaSharp C# DLLs to various `bin` folders.
