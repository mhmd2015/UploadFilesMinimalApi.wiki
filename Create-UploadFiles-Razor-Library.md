
Will explain step by step how to build a small and simple library to post files to the endpoints like API controllers or what called now the simple design API "Minimal API".

Open Visual Studio 2022 and create a new Razor Class Library project:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/1.png]]

Name the project with preferable name, I named **MasterBlazor.Forms.UploadFiles** as I'm building a framework and will call it MasterBlazor

and choose the location in your drive, I prefer to put in a new folder so you can upload all the whole folder into github.com: 

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/2.png]]

And choose .NET 7 in case you have multiple versions of .NET:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/3.png]]

As you will see the project template structure will be like the following, rename the **Component1.razor**  to **UploadFiles.razor** then remove the _ExampleJsInterop.razor_ and _exampleJsInterop.js_ while this project not need to JavaScript:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/4.png]]

Will use a native component called "InputFile" but needs to use NuGet:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/5.png]]

In the UploadFiles.razor add the we use the library for the InputFile control 

and will use the HttpClient service with the Json version System.Net.Http.Json:

Then add "InputFile" with a button for uploading, and a button for getting a list of uploaded files from server:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/6.png]]

In designing the component will add some [Parameters] but will not use it in this simple project:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/7.png]]

Then its important to create a simple custom file structure for uploading the files to the Minimal API,

The reason is to control the content in the time of uploading and receiving the in the API.

The FileName, the content, and the Id if required in my Blog project: 

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/8.png]]

Then will define a list of **IBrowserFile** to handle the files that been selected:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/9.png]]

Now its time after chose the files, and clicked on "Upload Files" button:

All the selected files will be in the list "selectedFiles", then with iteration to read a file and load its content in the MemoryStream.

Then add the bytes to a new class of UploadedFile to be ready to submit:

Finally, will post the UploadedFile to the API Endpoint: 

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/10.png]]

The second function is to call the API to get the list of files, and runs when click on "Show Files" button:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/11.png]]

Then try to rebuild the project to be sure everything is working before jump to the next step:

[[https://raw.githubusercontent.com/mhmd2015/UploadFilesMinimalApi/master/Images/12.png]]




