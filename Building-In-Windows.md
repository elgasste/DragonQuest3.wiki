## Visual Studio Code

To build in VSCode, you'll need to install the following extensions:

- Microsoft CMake tools
- Microsoft C/C++ Extensions

Once these are installed, you can select a CMake compiler kit by opening the command palette (`ctrl+shift+p`) and typing `CMake: Select a Kit`).

The next step is creating a `launch.json` file in the `.vscode` directory in the project's root folder. This will allow you to easily launch a debugger, here's an example of a `launch.json` file, with an accompanying `tasks.json` file (this will ensure the project is built every time you try to debug):

### launch.json

```
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug DragonQuest3",
      "type": "cppvsdbg",
      "request": "launch",
      "program": "${workspaceFolder}/build/Debug/DragonQuest3.exe",
      "cwd": "${workspaceFolder}",
      "console": "integratedTerminal",
      "stopAtEntry": false,
      "preLaunchTask": "build DragonQuest3 Debug"
    },
    {
      "name": "Release DragonQuest3",
      "type": "cppvsdbg",
      "request": "launch",
      "program": "${workspaceFolder}/build/Release/DragonQuest3.exe",
      "cwd": "${workspaceFolder}",
      "console": "integratedTerminal",
      "stopAtEntry": false,
      "preLaunchTask": "build DragonQuest3 Release"
    }
  ]
}
```

### tasks.json

```
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "build DragonQuest3 Debug",
      "type": "shell",
      "command": "cmake",
      "args": [
        "--build",
        "${workspaceFolder}/build",
        "--config",
        "Debug",
        "--target",
        "DragonQuest3"
      ],
      "options": {
        "cwd": "${workspaceFolder}"
      },
      "group": {
        "kind": "build",
        "isDefault": true
      },
      "problemMatcher": "$msCompile"
    },
    {
      "label": "build DragonQuest3 Release",
      "type": "shell",
      "command": "cmake",
      "args": [
        "--build",
        "${workspaceFolder}/build",
        "--config",
        "Release",
        "--target",
        "DragonQuest3"
      ],
      "options": {
        "cwd": "${workspaceFolder}"
      },
      "problemMatcher": "$msCompile"
    }
  ]
}
```

## Visual Studio

I haven't tried this in a while, but apparently it's really easy, just select "Open a local folder", and everything should be done. Select any target executable at the top, and it should just work.