The console is activated by pressing the **`** (left quote) key. The default access level of the console is *WithArg*, more about this below. If you wish to modify the acces level of the developer console this can be done by changing the access level setting found on the root node of the developer console scene. 

![image](https://github.com/hamsterbyte/Godot-4.x-.NET-Developer-Console/assets/34613447/49148d99-ff5d-42bc-a9f1-f553c39a0c7f)

There are 4 different access levels:

| Access Level        | Description                    |
| :------------------ | :---------------------        |
| `None`              | Completely disable the console |
| `Debug`             | Enabled for Editor and Debug builds |
| `WithArg`           | Enabled for Editor and Debug builds. Can be enabled for Release by adding -developer as a command line arg |
| `All`               | Always enabled |

When using the WithArg access level you will be required to execute the application with the **-developer** command line argument if you wish to enable the console. This can be easily done in Windows by creating a shortcut you your executable and appending the argument to the target

![image](https://github.com/hamsterbyte/Godot-4.x-.NET-Developer-Console/assets/34613447/887562fe-61bf-4547-bc96-9ceba442ed90)