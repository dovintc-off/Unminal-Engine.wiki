# Code Documentation Page

## 1. How to _Install_ and _Launch_ project?
``` bash 
git clone https://github.com/Xwared-Team/Engine-on-CSharp.git
cd Engine-on-CSharp
dotnet run
```
### _**Important! Before running the project, ensure you have [.NET 10+](https://dotnet.microsoft.com/download) installed. As of April 21, 2026, the engine officially supports only Windows 10 and later.**_
---
## 2 Getting Started with Development
* **Development Guidelines:**<br>
**1.** It is recommended to write the main code in [Main.cs](https://github.com/Xwared-Team/Engine-on-CSharp/blob/main/Main.cs)<br>
**2.** Create various modules in a folder **`./src/`**<br>
**3.** If a module contains more than 1 file, you should put it in a separate folder. For example **`./src/ModuleName/`**<br>
**4.** Use a single [namespace](https://wikipedia.org/wiki/namespace) in modules i.e. **`namespace EOCS;`**<br>