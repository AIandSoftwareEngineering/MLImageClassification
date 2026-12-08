Watch more about project on YouTube [https://youtu.be/ExPjoUnLRyY?si=UriiXgFXyYX0wQWQ](https://youtu.be/EbL2IWm-3n8?si=QP4da3iCPtZnzz9S)

## Troubleshooting

### Model Builder training fails: `Could not load file or assembly 'Microsoft.CodeAnalysis.CSharp, Version=4.9.0.0'`

**Symptom:** In Visual Studio 2026 (VS 18), you click **Train** in Model Builder. Training stops almost at once, but the countdown keeps running. The Model Builder log (its path is on the first line of the Output window, for example `...\MLVSTools\logs\MLImageClassification-*.txt`) contains:

```
Could not load file or assembly 'Microsoft.CodeAnalysis.CSharp, Version=4.9.0.0, ...'. The system cannot find the file specified.
   at Microsoft.ML.AutoML.Entity.FromExpression(String expression)
   ...
   at Microsoft.ML.ModelBuilder.AutoMLService.LocalImageClassificationExperiment.ExecuteAsync(...)
```

**Cause:** This is a packaging bug in the Model Builder extension, not a problem in this project. Model Builder's AutoML service (`AutoMLService`) needs the Roslyn (C# compiler) DLLs, but they aren't installed in its folder:

```
C:\Program Files\Microsoft Visual Studio\18\Community\Common7\IDE\CommonExtensions\Microsoft\ModelBuilder\AutoMLService\
```

**Fixes, in order of preference:**

1. **Update or repair Visual Studio.** Open Visual Studio Installer and run **Update**, or **Repair** if no update is offered. Also check **Extensions → Manage Extensions → Updates** for a newer *ML.NET Model Builder*.

2. **Copy the missing DLLs by hand.** This changes your Visual Studio install, so do it only if option 1 doesn't help. It needs an administrator PowerShell.

   Get the `Microsoft.CodeAnalysis.Common` and `Microsoft.CodeAnalysis.CSharp` packages, version **5.0.0** (the version in the service's `Microsoft.ML.ModelBuilder.AutoMLService.deps.json`). If they aren't already in `%USERPROFILE%\.nuget\packages`, restore any project that references them, or download them from nuget.org. Then run:

   ```powershell
   $n = "$env:USERPROFILE\.nuget\packages"
   $d = "C:\Program Files\Microsoft Visual Studio\18\Community\Common7\IDE\CommonExtensions\Microsoft\ModelBuilder\AutoMLService"
   Copy-Item "$n\microsoft.codeanalysis.common\5.0.0\lib\net9.0\Microsoft.CodeAnalysis.dll" $d -Force
   Copy-Item "$n\microsoft.codeanalysis.csharp\5.0.0\lib\net9.0\Microsoft.CodeAnalysis.CSharp.dll" $d -Force
   ```

   Then **close Visual Studio completely**, open it again, and train. The old AutoML service process doesn't load the new files while it's running.

   - If the log then shows a similar error for another assembly (for example `Microsoft.CodeAnalysis.Workspaces`), copy that DLL from its 5.0.0 package in the same way.
   - A Visual Studio update or repair may delete these files. If the update didn't fix Model Builder, copy them again.
   - If your edition isn't Community, replace `Community` in the path (for example with `Professional` or `Enterprise`).

3. **Train without the Visual Studio UI.** The ML.NET CLI comes with its own dependencies, so this bug doesn't affect it:

   ```powershell
   dotnet tool install -g mlnet-win-x64
   mlnet image-classification --dataset "<path to image folder>" --name MLImageClassification
   ```

   If `dotnet tool install` fails with *"Command 'mlnet' conflicts with an existing command from another tool"*, the old `mlnet` package is installed. It needs .NET Core 3.1, so running it fails with *"You must install or update .NET"*. Check what's installed with `dotnet tool list -g`, remove the old package, and install again:

   ```powershell
   dotnet tool uninstall -g mlnet
   dotnet tool install -g mlnet-win-x64
   ```

   The image folder must contain one subfolder per class (the folder name is the label).
