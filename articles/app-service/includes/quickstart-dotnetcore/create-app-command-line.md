---
author: btardif
ms.author: byvinyal
ms.topic: include
ms.date: 12/11/2026
ms.service: azure-app-service
---

1. Open a terminal window on your machine to a working directory. Create a new .NET web app by using the [dotnet new webapp](/dotnet/core/tools/dotnet-new#web-options) command, and then change directories into the newly created app.

   <!-- Please keep the following commands in two lines instead of one && separated line. The latter doesn't work in PowerShell -->

   ```dotnetcli
   dotnet new blazor -n MyFirstAzureWebApp --framework net10.0
   cd MyFirstAzureWebApp
   ```

1. From the same terminal session, run the application locally by using the [dotnet run](/dotnet/core/tools/dotnet-run) command.

   ```dotnetcli
   dotnet run --urls=https://localhost:5001/
   ```

1. Open a web browser, and navigate to the app at `https://localhost:5001`.

   You see the template ASP.NET Core 10.0 web app displayed in the page.

   :::image type="content" source="../../media/quickstart-dotnetcore/web-app-net-10.png" alt-text="Screenshot of Visual Studio Code - ASP.NET Core 10.0 in local browser." lightbox="../../media/quickstart-dotnetcore/web-app-net-10.png" border="true":::
