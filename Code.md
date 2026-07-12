# Code Documentation Page

## 1. How to _Install_ and _Launch_ project?
``` bash 
git clone https://github.com/dovintc-off/Unminal-Engine.git
cd Unlinal-Engine
dotnet run
```
### _**Important! Before running the project, ensure you have [.NET 10+](https://dotnet.microsoft.com/download) installed. As of April 21, 2026, the engine officially supports only Windows 10 and later.**_
---
## 2 Getting Started with Development
* **Development Guidelines:**<br>
**1.** It is recommended to write the main code in [Main.cs](https://github.com/dovintc-off/Unminal-Engine/blob/main/Main.cs)<br>
**2.** Create various modules in a folder **`./src/`**<br>
**3.** If a module contains more than 1 file, you should put it in a separate folder. For example **`./src/ModuleName/`**<br>
**4.** Use a single [namespace](https://wikipedia.org/wiki/namespace) in modules i.e. **`namespace Unminal;`**<br>
## Engine Functions
### SkyBox
1. Import SkyBox Module: `using Unminal.Render.SkyBox;`
2. Create Base variable 'SkyBox? _skybox;'
3. In 'OnLoad' method create skybox: 
``` C#
string[] skyboxFaces = {
    "PathToRight.png",
    "PathToLeft.png",
    "PathToTop.png",
    "PathToBottom.png",
    "PathToFront.png",
    "PathToBack.png"
};
_skybox = new SkyBox(skyboxFaces);
```
4. In 'OnRenderFrame' method draw this skybox _**first**_:
``` C#
GL.DepthMask(false);
_skybox!.Draw(_view, _projection);
GL.DepthMask(true);
```