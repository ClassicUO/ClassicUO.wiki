## Introduction
ClassicUO is distributed mainly with launcher. You can get a copy from [here](https://www.classicuo.eu/).



## How can i make my users to run ClassicUO without dealing with settings.json?
This is what ClassicUO NEEDS to run.
You can add other args. Read [this one](https://github.com/andreakarasho/ClassicUO/wiki/Launch-Arguments) to get others arguments.

**`ClassicUO.exe -uopath "ULTIMA//ONLINE//PATH" -clientversion "0.0.0.0" -ip "SERVER_ADDRESS" -port PORT_NUMBER`**


## ClassicUO and client.exe at the same folder level
From 0.1.3.0 version, ClassicUO can be placed into your Ultima Online game directory without dealing with the settings.json or any external arg.
Infact ClassicUO will search for the required uo files from that folder and the version will be automatically taken from the original client.exe.
So we can drop the `-uopath` and `-clientversion` args.

**`ClassicUO.exe -ip "SERVER_ADDRESS" -port PORT_NUMBER`**

## Run ClassicUO from your custom launcher
This is C# code, but i think it is easy to understand if you don't know C#.

To maintain a crossplatform compatibilty, you have to maintain the struct folder that i used to release.

On *nix OS you have tu run the script "ClassicUO". It will automatically download what's you need and pick the right file to launch.

```csharp

// Helper class to build arguments
sealed class LaunchArguments
{
    private readonly Dictionary<string, string> _args = new Dictionary<string, string>();

    // key does not need of '-'
    public void Append(string key, string value)
    {
        _args[key] = value;
    }

    // serialize all arguments
    public override string ToString()
    {
        StringBuilder sb = new StringBuilder();

        foreach (KeyValuePair<string, string> k in _args)
        {
            sb.AppendFormat("-{0} \"{1}\"", k.Key, k.Value);
            sb.Append(" ");
        }
        return sb.ToString();
    }

    public void Clear()
    {
        _args.Clear();
    }
}

public void LaunchClassicUO()
{
    LaunchArguments la = new LaunchArguments();
	
    // append the classicuo path location and version [optionally if you run cuo directly from the UO folder]
    la.Append("cuopath", "C:\\UO");
    la.Append("clientversion", "0.0.0.0");

    // IP & port
    la.Append("ip", "127.0.0.1");
    la.Append("port", "2593");

    string cuopath = "./";
    string args = la.ToString();

    string is_unix = Environment.OSVersion.Platform != PlatformID.Win32NT &&
                     Environment.OSVersion.Platform != PlatformID.Win32Windows &&
                     Environment.OSVersion.Platform != PlatformID.Win32S &&
                     Environment.OSVersion.Platform != PlatformID.WinCE;

    string cuo_to_run = "ClassicUO";
    if (!is_unix)
    {
        cuo_to_run  += ".exe";
    }

    Process.Start(new ProcessStartInfo()
    {
        WorkingDirectory = cuopath, // classicuo path
        Arguments = args, // classicuo startup args
        CreateNoWindow = false, // run cuo in another indipendent window
        FileName = Path.Combine(cuopath, cuo_to_run); // classicuo path + cuo name
    });
}
```
