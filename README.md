# Blazor DataGrid - RemoteSaveAdaptor with CRUD

This example shows that how to bind local data and perform CRUD at server by using RemoteSaveAdaptor.

## Overview

To perform all Grid Actions (like paging, filtering, sorting) in client-side except the CRUD operations, that should be interacted with server-side to persist data. It can be achieved in Grid by using **RemoteSaveAdaptor**.

Datasource must be set to json property and set **RemoteSaveAdaptor** to the adaptor property. CRUD operations can be mapped to server-side using insertUrl, updateUrl, removeUrl properties.

## Features

- **Hybrid Data Operations** – Client-side efficiency meets server-side persistence
- **Real-time Grid Interactions** – Instant UI updates for user actions
- **Sample Data** – Pre-populated with order records for testing
- **Syncfusion Components** – Industry-standard DataGrid with comprehensive features

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## Run with Visual Studio

**Visual Studio 2026**:

* Open the project (`RemoteSaveAdaptor.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `RemoteSaveAdaptor.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

## References

- [Remote Data Binding Guide](https://help.syncfusion.com/grid-sdk/blazor/data-grid/data-binding/remote-data)
- [Live Example](https://blazor.syncfusion.com/demos/datagrid/remote-data?theme=fluent2)
- [Blazor Hosting Models](https://learn.microsoft.com/aspnet/core/blazor/hosting-models)