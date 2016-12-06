Downloads/Uploads with progress are supported by the UWP part of the Portable WebDAV Library only.

But there is a simple way to implement download/upload with progress in the NetFx part of the library:
There is a [ProgressMessageHandler](https://msdn.microsoft.com/en-us/library/system.net.http.handlers.progressmessagehandler(v=vs.118).aspx) implemented in the ASP.NET Web API Client: https://www.nuget.org/packages/Microsoft.AspNet.WebApi.Client/ which can be used in order to visualize progress of download/upload.

To use the ProgressMessageHandler:
* Right click on your project in Visual Studio 
* _Manage NuGet Packages..._

![unbenannt](https://cloud.githubusercontent.com/assets/9428899/20933749/4e853042-bbd9-11e6-89ad-f1f4fdd786eb.png)

* Then add _Microsoft.AspNet.WebApi.Client_ NuGet package to your solution:

![unbenannt2](https://cloud.githubusercontent.com/assets/9428899/20933829/846bf024-bbd9-11e6-97bb-f6afa611b997.png)

* With the NuGet package added, you can chain a ProgressMessageHandler with a HttpClientHandler in order to get progress information:

```csharp
private async void button1_Click(object sender, EventArgs e)
{
    var credentials = new NetworkCredential("UserName", "MyPassword");
    HttpClientHandler httpMessageHandler = new HttpClientHandler() { Credentials = credentials };
    ProgressMessageHandler progressMessageHandler = new ProgressMessageHandler();
    progressMessageHandler.HttpReceiveProgress += ProgressMessageHandler_HttpReceiveProgress;
    progressMessageHandler.InnerHandler = httpMessageHandler;

    var webDavSession = new WebDavSession(@"http://www.myserver.com/webdav/", progressMessageHandler);

    using (Stream s = new FileStream(@"C:\temp\file.img", FileMode.OpenOrCreate))
    {
        var result = await webDavSession.DownloadFileAsync(@"file.img", s);
    }
}

private void ProgressMessageHandler_HttpReceiveProgress(object sender, HttpProgressEventArgs e)
{
    // Handle the download progress here.
    var transferred = e.BytesTransferred;
    var percentage = e.ProgressPercentage;
    // ...
}
```

Upload progress can be tracked in a similar manner, you just have to use the `HttpReceiveProgress` event handler of the ProgressMessageHandler.

