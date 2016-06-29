# Import Library

Compile the Project on Debug/Release depends on your own desire. and then import the TeleTurk.Core.dll into your project.
You can use the Library by calling the Teleturk's namespaces Like this:

```csharp
using TeleTurk.Core;
using TeleTurk.Core.Auth;
using TeleTurk.Core.MTProto;
using TeleTurk.Core.Network;
```

Then you can use libraries functions.

# Authentication

For the Authentication you need to register to telegram and request a Auth Key so TeleTurk can create a session file that will be use for later sign Ins!
the code above can do this for you : 

```csharp
public async Task AuthUser()
{
   var store = new FileSessionStore();
   var client = new TelegramClient(store, "session");

   await client.Connect();

   var hash = await client.SendCodeRequest();
   var code = "1234"; // you can change code in debugger

   var user = await client.MakeAuth(hash, code);
}
```

> if you want to test it in Console applications you can set a BreakPoint to `var code = "1234";` So application will stops there and you can change the variable to the code you have received on your telegram account and then Continue.
Or you can save the hash in another place like file or even memery and after you get the code on your telegram account you can call `var user = await client.MakeAuth(hash, code);` and Make authentication.

## Full Example for Authentication a User using TeleTurk

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Text;
using System.Threading;
using System.Threading.Tasks;
using TeleTurk.Core;
using TeleTurk.Core.Auth;
using TeleTurk.Core.MTProto;
using TeleTurk.Core.Network;

namespace TeleTurk.Core
{
    class Program
    {
        public string hash;
        public string code;
        public TelegramClient client;
        static void Main(string[] args)
        {
            Program pro = new Program();
            Task.WaitAll(pro.AuthUser());
        }

        public async Task AuthUser()
        {
            var store = new FileSessionStore();
            client = new TelegramClient(store, "session");

            Log("Trying to connect to telegram Server ...", "Info");

            await client.Connect();

            hash = await client.SendCodeRequest();
            
            if (hash != null)
            {
                await MakeAuthentication();
            }
            else
            {
                Log("Couldn't get the hash Code!", "Error");
            }

            Console.ReadKey();
        }

        public async Task MakeAuthentication()
        {
            Log("Please Insert the Code you have Recieved from Telegram on your Account : ", "Input");
            code = Console.ReadLine();
            var user = await client.MakeAuth(hash, code);

            if (user != null)
            {
                Log(user.ToString(), "Info");
                Log("Connected!", "Info");
            }
            else
            {
                Log("Couldn't Authenticat with requested user!", "Error");
            }
        }

        static void Log(string value, string type)
        {
            if (type == "Error")
            {
                Console.ForegroundColor = ConsoleColor.Red;
                value = "** " + value + " **";
            }  
            else
                Console.ForegroundColor = ConsoleColor.Cyan;

            if (type == "Input")
                Console.Write(value);
            else
                Console.WriteLine(value);

            Console.ResetColor();
        }
    }
}
```