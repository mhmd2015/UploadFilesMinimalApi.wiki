[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/MasterBlazorFilesUpload2.png]]

Create Blazor Wasm project:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-301.png]]

Give it the name and location:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-302.png]]

No need to create the server project, uncheck the "ASP.NET Core Hosted" if its checked:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-303.png]]

The project template will be like this:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-304.png]]

open the file .csproj and include the project [MasterBlazor.Forms.UploadFiles](https://github.com/mhmd2015/UploadFilesMinimalApi/wiki/Create-UploadFiles-Razor-Library)

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-305.png]]

in the _Imports.razor, add @using for the UploadFiles Control:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-306.png]]

Then simply add the following to the Index.razor:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-307.png]]

That's it, the project now is ready to open the index razor and show the upload control.
