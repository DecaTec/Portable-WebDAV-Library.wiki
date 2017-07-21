The Portable WebDAV Library has full HTTP/2 support. But for compatibility reasons (Xamarin), the default is still HTTP/1.1.

In oder to use HTTP/2, use the property `HttpVersion` or an overloaded constructor of `WebDavClient`/`WebDavSession`:

````csharp
public async Task<IList<WebDavSessionItem>> List()
{
    // The base URL of the WebDAV server.
    var webDavServerUrl = @"http://www.myserver.com/webdav/";

    // Specify the user credentials and use it to create a WebDavSession instance.
    var credentials = new NetworkCredential("MyUsername", "MyPassword");

    using (var webDavSession = new WebDavSession(webDavServerUrl, credentials, new Version(2, 0)))
    {
        // You could also use the property HttpVersion to use HTTP/2:
        // webDavSession.HttpVersion = new Version(2, 0);

        var list = await webDavSession.ListAsync("/");
        return list;
    }
}
````