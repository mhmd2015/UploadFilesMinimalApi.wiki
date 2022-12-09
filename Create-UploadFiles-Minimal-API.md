
**Create the Minimal API control**

Create the project by choosing "ASP.NET Core Web API":

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-201.png]]

Give the name and location:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-202.png]]

Set the setting to choose Minimal API instead of BaseController:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-203.png]]

Project template:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-204.png]]

Add new class file FilesEndPoint.cs:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-205.png]]

In this file create a new class, the same what in [MasterBlazor.Forms.UploadFiles](https://github.com/mhmd2015/UploadFilesMinimalApi/wiki/Create-UploadFiles-Razor-Library)

The reason from not creating a shared project to make this class available to client and API is to demo this service working as Microservice and completely standalone from other project:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-206.png]]

Add new static class FilesEndpoints

then add a static function MapFilesEndpoints with IEndpointRouterBuilder parameter
This class will work the same as builder in the program.cs

then define the app from the this builder (routes) to give the initial route for this class, equivilants to MVC controllers:

`[Route("api/[controller]")]`

`[ApiController]`

`public class FilesController : ControllerBase`


then create a function for post app.MapPost("/Upload"), ...)

equivilant to :

`[HttpPost]`

`[Route("api/Files/Upload")]`

`public somefunciton(){}`


Inside this function will receive the file in the same way the UploadFiles control has built, and generte the path.

Can read the bytes of the file content directly from System.IO.File object then write it to the new created file:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-207.png]]

Add new folder to save the received files:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-208.png]]

Then add the static function MapFilesEndpoints() to the Program.cs

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-209.png]]

Now its time of building the run this API project:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-210.png]]
