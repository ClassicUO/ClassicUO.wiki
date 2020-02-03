## Introduction
Probably i'll drop the support for the famous and hated `settings.json` file from the next officiale release [0.1.4.0]

Why? 

The main reason is the difficulty level to read/write a JSON file for the end user, secondly this file was a quick way FOR ME to try different server configurations. So basically it is a debug stuff.

## How can i make my users to run ClassicUO if you drop the settings.json?
This is what ClassicUO NEEDS to run.
You can add other args. Read [this one](https://github.com/andreakarasho/ClassicUO/wiki/Launch-Arguments) to get others arguments.

**`ClassicUO.exe -uopath "ULTIMA//ONLINE//PATH" -clientversion "0.0.0.0" -ip "SERVER_ADDRESS" -port PORT_NUMBER`**


## ClassicUO and client.exe at the same folder level
First of all ClassicUO 0.1.3.0 now can be placed into the UO directory and if you will run it without any settings.json or args, the game will search for the required uo files from this folder and the version will be automatically taken from the original client.exe.
But we are missing something really important: server address!
So we need to tell to ClassicUO where we want to login.

**`ClassicUO.exe   -ip "SERVER_ADDRESS"  -port PORT_NUMBER`**

## Run ClassicUO from your custom launcher
This is C# code, but i think it is easy to understand if you don't know C#.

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
	la.Append("cuopath", 		"C:\\UO");
	la.Append("clientversion", 	"0.0.0.0");

        
        // IP & port
	la.Append("ip", 		"127.0.0.1");
	la.Append("port", 		"2593");

	
	string cuopath = "./";
	string args = la.ToString();

	Process.Start(new ProcessStartInfo()
	{
		WorkingDirectory = cuopath,                        // classicuo path
		Arguments = args,                                  // classicuo startup args
		CreateNoWindow = false,                            // run cuo in another indipendent window
		FileName = Path.Combine(cuopath, "ClassicUO.exe"); // classicuo path + cuo name
	});
}

```

