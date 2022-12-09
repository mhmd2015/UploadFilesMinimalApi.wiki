Its the time of run the application,

The application so far looks as following, and its time to run the API and the Client side in the same time:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-401.png]]

Right click on the solution, then click on Properties

Choose the option of Multiple startup projects and choose the following:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-402.png]]

Then run it, the 2 projects will be popup, and the upload control is now on the home page,

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-403.png]]

lets try to upload a file, click on the "Choose" then find a file from your computer, and hit the upload button:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-404.png]]

Ops, there is an error: 

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-405.png]]

Lets open the developer tool in the browser and see what is the error,

it looks something like CORS issue, and this because we are running a Blazor WebAssembly not a server project.

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-406.png]]

So the simple solution to solve this issue is by adding the CORS feature to project as follow:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-407.png]]

Then at bottom of Program.cs add the:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-408.png]]

Lets run it again, to upload the file:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-409.png]]

and here is the uploaded file:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/b2-410.png]]


In a very simple words .NET 7 is a powerful tool that make this work easy.
