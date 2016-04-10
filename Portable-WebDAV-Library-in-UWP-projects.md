**IMPORTANT:**
This information is outdated with version 0.3.0.0 of the Portable WebDAV Library. When using v0.3.0.0 (or later), there is no need for the workaround anymore because the library was split in two separate parts: **DecaTec.WebDav.NetFx** (for .NET Framework, Windows 8, Windows Phone8 and ASP.NET Core) and **DecaTec.WebDav.Uwp** (for Windows 8.1, Windows Phone 8.1 and UWP apps).

***


The Portable WebDAV Library is compatible with .NET Framework 4.5, Windows 8/8.1, Windows Phone 8/8.1, ASP.NET Core 5.0 and of course the Universal Windows Platform (UWP).

The library contains the class _WebDavClient_ which derives from [System.Net.Http.HttpClient](https://msdn.microsoft.com/en-us/library/system.net.http.httpclient(v=vs.118).aspx) in order to send WebDAV requests. 
Unfortunately, there is a bug in the System.Net.Http assembly which is references in UWP projects (see [MSDN forums](https://social.msdn.microsoft.com/Forums/vstudio/en-US/ff66088c-6705-40c0-b839-491b6ed6eb76/uwpwindows-10-bug-in-httpclienthttpwebrequest-when-using-network-credentials?forum=wpdevelop)).
When trying to access WebDAV resources with some credentials (using _WebDavClient_ or _WebDavSession_), the following exception will be thrown:
> System.Net.Http.HttpRequestException: An error occurred while sending the request. ---> System.NotSupportedException: This IRandomAccessStream does not support the GetInputStreamAt method because it requires cloning and this stream does not support cloning.

This bug will be fixed in a future release of the System.Net.Http assembly. Until then, a workaround has to be used.

## Workaround
In order to use the Protable WebDAV Library in a UWP project, a reference to a pre-release version of System.Net.Http has to be added:
* Right click on your project in Visual Studio 
* _Manage NuGet Packages..._

![](https://cloud.githubusercontent.com/assets/9428899/14184677/9ec47a0e-f776-11e5-9caa-4c306d088d6a.png)
* Browse
* Search for 'System.Net.Http' and tick the option _Include prerelease_
* Install the latest beta version of this package

![](https://cloud.githubusercontent.com/assets/9428899/14184678/9ec48878-f776-11e5-9374-a4c89cef5f98.png)

**Keep in mind that when using a pre-release package, there might be other bugs or side effects.**

As soon as the System.Net.Http assembly got updated, this workaround will not longer be necessary.