# Blazor File Upload with JWT Authentication

File uploads are a common requirement in modern web applications. In this tutorial, we will explore how to integrate the Syncfusion Blazor File Upload component with JWT (JSON Web Token) authentication in a Blazor application.

## Overview

This sample is a Blazor Web App with interactive WebAssembly render mode (.NET 10). It demonstrates how to secure file upload operations in a Blazor application using the Syncfusion [Blazor File Upload](https://www.syncfusion.com/blazor-components/blazor-file-upload) component and authorization headers sent to server-side endpoints. The application shows how authenticated upload requests can be handled by ASP.NET Core controller actions that validate incoming authorization information before saving or removing files. This approach helps developers protect upload APIs while maintaining a seamless client-side upload experience.

## Key Features

- Configures `UploaderAsyncSettings` with `SaveUrl="api/FileAction/Save"` and `RemoveUrl="api/FileAction/Remove"` to connect the uploader with ASP.NET Core backend endpoints.
- Handles the `FileSelected` event through the `onFileSelect` method to add a custom `Authorization` header to upload requests.
- Handles the `BeforeRemove` event through the `onRemove` method to add a custom `Authorization` header to file removal requests.
- Uses the `CurrentRequest` property to send custom request headers from the client to the server during upload and delete operations.
- Implements a `Save(IList<IFormFile> UploadFiles)` API action to process uploaded files and validate incoming authorization headers.
- Implements a `Remove(IList<IFormFile> UploadFiles)` API action to process authenticated file deletion requests.
- Reads the `Authorization` header from `Request.Headers` on the server before performing file operations.
- Returns HTTP 401 responses when authorization validation fails.
- Saves uploaded files to the application's web root directory using `FileStream` and server-side file handling APIs.
- Prevents duplicate file creation by checking whether the target file already exists before saving.
- Deletes existing files from the server when authenticated remove requests are received.
- Provides server-side error handling and custom response messages for upload, duplicate file, authorization, and file removal scenarios.

## Prerequisites

- [Visual Studio 2022](https://visualstudio.microsoft.com/vs/) or [Visual Studio Code](https://code.visualstudio.com/)
- [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)

## How to Run the Project

**Visual Studio 2022**

1. Clone the repository.
2. Open `BlazorFileUploadJWT.sln`.
3. Restore NuGet packages.
4. Build the solution.
5. Set the `BlazorFileUploadJWT` project as the startup project if prompted.
6. Run the application using `Ctrl+F5`.

**Visual Studio Code**

1. Open the repository folder in Visual Studio Code.
2. Open the integrated terminal.
3. Navigate to the Blazor Web App (server) project directory:

```bash
cd BlazorFileUploadJWT
```

4. Restore project dependencies:

```bash
dotnet restore
```

5. Run the application:

```bash
dotnet run
```

6. Open the local URL displayed in the terminal after the application starts.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- Documentation: https://blazor.syncfusion.com/documentation/file-upload/getting-started-with-web-app

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
