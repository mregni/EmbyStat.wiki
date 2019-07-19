# Windows - Kestrel hosting

The app can use the self-hosting features of .NET CORE. This is a very easy way to launch the server but you will be stuck with a command window open. You do need to install the dotnet runtime yourself.

1. Download the dotnet runtime [here](https://www.microsoft.com/net/download/Windows/run)
2. Download the proper artifact.
3. Unzip it to a folder of your choice.
4. Open a command prompt in the folder 
5. Run the following command: `dotnet run EmbyStat.Web.dll`
6. Wait a moment and go to [http://localhost:6555](http://localhost:6555)