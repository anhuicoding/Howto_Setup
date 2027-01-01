## Basic setup
- Install extension "C/C++" made by Microsoft
- beautifier/formatter
    - use embedded clang-format
    - use Google style as fallback (just personal preference)

## Setup C++ IntelliSense
To set up C++ IntelliSense in VS Code, you need three things:
- a C/C++ compiler on your system,
- the Microsoft C/C++ extension, and 
- a compiler/include configuration
so IntelliSense knows where your headers and standard library live.

1. Install a C++ compiler:
Prerequisite.
- Install a toolchain for your OS so IntelliSense can query system include paths and macros:
    - Windows: Install MSVC (Visual Studio Build Tools) or MinGW-w64 via MSYS2, and add its `bin` folder to `PATH` if using MinGW.
    - macOS: Run `xcode-select --install` in Terminal to install Apple Clang / Command Line Tools.
    - Linux: Install GCC/G++ (for example, `sudo apt install build-essential` on Debian/Ubuntu).
    Verification: Running `g++ --version` or `clang++ --version` in a terminal prints a version string without "not found."

2. Install the C/C++ extension:
2 min.

Open Extensions (`Ctrl+Shift+X` on Windows/Linux, `Cmd+Shift+X` on macOS), search for C/C++ (`ms-vscode.cpptools`), and install it. Add CMake Tools or Makefile Tools only if your project uses them.
Verification: Opening a `.cpp` file shows `{} / C++` in the bottom status bar.

3. Configure IntelliSense for your workspace:
3 min.

Open a project folder (single files have limited context), then open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) and run C/C++: Edit Configurations (UI):
- Set Compiler path to your compiler binary (e.g., `/usr/bin/g++` or your `MinGW/MSVC` path).
- Set IntelliSense mode to match your OS and architecture (e.g., `windows-msvc-x64`, `linux-gcc-x64`, or `macos-clang-x64`).
- Set C++ standard (e.g., `c++17` or `c++20`).
Verification: A `.vscode/c_cpp_properties.json` file is created, and hovering `{}` in the status bar shows IntelliSense ready rather than "Not configured".

4. Wire up custom headers or build systems:
As needed.
- Plain folders: Add custom header directories to `includePath` (use `${workspaceFolder}/**` only if you need recursive scanning).
- CMake / Ninja / Bazel: Generate a `compile_commands.json` database and point `compileCommands` to `${workspaceFolder}/compile_commands.json` (or let CMake Tools act as the configuration provider) so flags and defines match actual builds.
Verification: #include squiggles clear on project headers and Go to Definition jumps to the right overload.

Minimal `c_cpp_properties.json` reference
If you prefer editing `.vscode/c_cpp_properties.json` directly (via C/C++: Edit Configurations (JSON)), keep it focused on your compiler and project paths rather than duplicating system headers:
```json
{
  "configurations": [
    {
      "name": "Linux",
      "compilerPath": "/usr/bin/g++",
      "cStandard": "c17",
      "cppStandard": "c++20",
      "intelliSenseMode": "linux-gcc-x64",
      "includePath": [
        "${workspaceFolder}/include"
      ],
      "compileCommands": "${workspaceFolder}/build/compile_commands.json"
    }
  ],
  "version": 4
}
```

Quick troubleshooting checks
- Red squiggles on STL headers (`<vector>`, `<iostream>`): Usually a wrong `compilerPath` or missing `PATH` entry.   
- Stale symbols after switching branches or CMake presets: Run C/C++: Reset IntelliSense Database from the Command Palette, or regenerate `compile_commands.json`.
Heavy/slow parsing on large repos: Prefer `compile_commands.json` or a build-extension provider over broad recursive `includePath` globs.

Set Up C/C++ in Visual Studio Code: Step-by-Step Tutorial (in YouTube)   
This walkthrough covers installing the extension, wiring up a compiler toolchain, and checking the workspace configuration files in one sequence.

## Build setup - For single file build (Version 1)
To build a C++ file in VS Code with the Microsoft C/C++ extension (`ms-vscode.cpptools`), you configure a **build task** in `.vscode/tasks.json` that invokes your compiler (`g++`, `clang++`, or `cl.exe`), then run it with `Ctrl+Shift+B` (or `Cmd+Shift+B` on macOS). If you already set up IntelliSense earlier, your compiler is likely already in place.

1. **Open the folder and active .cpp file:** Prerequisite.
Open your project folder via **File > Open Folder...** (not a loose single file if you want persistent tasks), and focus the `.cpp` file you want to compile in the editor.
*Verification:* The Explorer sidebar shows your folder and the active tab ends in `.cpp`.


2. **Generate a default tasks.json:** 1 min.
Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`), run **Tasks: Configure Default Build Task**, and select the detected compiler entry (for example, **C/C++: g++.exe build active file**, **g++ build active file**, or **clang++ build active file**).
*Verification:* VS Code creates `.vscode/tasks.json` and opens it in the editor.


3. **Run the build task:** 1 min.
Press `Ctrl+Shift+B` (Windows/Linux) or `Cmd+Shift+B` (macOS)—or run **Tasks: Run Build Task** from the Command Palette.
*Verification:* The bottom **Terminal** panel prints the compiler command and finishes with `Build finished with exit code 0.` (and `0` errors in **Problems**).


4. **Run the compiled binary:** As needed.
Switch to the integrated Terminal (`Ctrl+~` / `Cmd+~` or **Terminal > New Terminal**) and execute the output file from your configured `args` path (for example, `./main` or `.\main.exe`).
*Verification:* Your program's expected stdout appears without a "command not found" or missing-DLL error.


### Reference `.vscode/tasks.json` for a single file

VS Code's generated file usually works as-is; if you need to inspect or adjust flags, keep `label` as the default build task and match `${fileDirname}` / output naming to your OS:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "type": "cppbuild",
      "label": "C/C++: g++ build active file",
      "command": "/usr/bin/g++",
      "args": [
        "-fdiagnostics-color=always",
        "-g",
        "-std=c++20",
        "${file}",
        "-o",
        "${fileDirname}/${fileBasenameNoExtension}"
      ],
      "options": {
        "cwd": "${fileDirname}"
      },
      "problemMatcher": ["$gcc"],
      "group": {
        "kind": "build",
        "isDefault": true
      }
    }
  ]
}

```

On Windows with MSVC, use a **Developer Command Prompt for VS** (or launch VS Code from it) so `cl.exe` and the MSVC environment variables are initialized before building.

### Common build roadblocks

* **No compiler tasks appear:** Your compiler isn't on `PATH` (or you're on Windows without MSVC initialized in the shell).
* **Undefined reference / linker errors across multiple `.cpp` files:** Single-file `tasks.json` only compiles `${file}`. Either pass all source files in `args` or move to a multi-file build system (CMake / Makefile).
* **Wrong C++ standard or missing warnings:** Add `-Wall -Wextra` and your `-std=c++...` flag to `args`, then re-run `Ctrl+Shift+B` / `Cmd+Shift+B`.

## Build setup - For single file build (version 2)
Run Tasks: Configure Default Build Task and pick C/C++: g++.exe build active file, or update .vscode/tasks.json so Windows uses g++.exe and .exe output:
``` json
{
  "version": "2.0.0",
  "tasks": [
    {
      "type": "cppbuild",
      "label": "C/C++: g++.exe build active file",
      "command": "C:\\msys64\\ucrt64\\bin\\g++.exe",
      "args": [
        "-fdiagnostics-color=always",
        "-g",
        "-std=c++20",
        "${file}",
        "-o",
        "${fileDirname}\\${fileBasenameNoExtension}.exe"
      ],
      "options": {
        "cwd": "${fileDirname}"
      },
      "problemMatcher": ["$gcc"],
      "group": {
        "kind": "build",
        "isDefault": true
      }
    }
  ]
}
```
Verification: Pressing Ctrl+Shift+B finishes with exit code 0 and creates <file>.exe next to your .cpp source.

## Build setup - Working Examples
the tasks.json file
```json
{
	"version": "2.0.0",
	"tasks": [
		{
			"type": "cppbuild",
			"label": "C/C++: g++.exe build active file",
			"command": "C:/mingw/bin/g++.exe",
			"args": [
				"-fdiagnostics-color=always",
				"-g",
				"-std=c++17",
				"${file}",
				"-o",
				"${fileDirname}\\${fileBasenameNoExtension}.exe"
			],
			"options": {
				"cwd": "C:/mingw/bin"
			},
			"problemMatcher": [
				"$gcc"
			],
			"group": "build",
			"detail": "compiler: C:/mingw/bin/g++.exe"
		}
	]
}
```

## Build setup - For multiple files project
To build multiple C++ files in VS Code with MinGW, you have two practical options: **compile all `.cpp` files together in `.vscode/tasks.json`** (best for small projects), or **use `mingw32-make` / CMake** (best once you have more than a handful of files or subfolders).

### Option 1: Compile multiple `.cpp` files with `tasks.json` (simplest)

Single-file builds fail with `undefined reference` linker errors because `${file}` only passes the active file. Replace `${file}` in `.vscode/tasks.json` with `${fileDirname}\\*.cpp` (or list each file explicitly if your sources span subfolders):

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "type": "cppbuild",
      "label": "C/C++: g++.exe build project",
      "command": "C:\\msys64\\ucrt64\\bin\\g++.exe",
      "args": [
        "-fdiagnostics-color=always",
        "-g",
        "-std=c++20",
        "-Wall",
        "-Wextra",
        "${workspaceFolder}\\src\\*.cpp",
        "-I",
        "${workspaceFolder}\\include",
        "-o",
        "${workspaceFolder}\\build\\app.exe"
      ],
      "options": {
        "cwd": "${workspaceFolder}"
      },
      "problemMatcher": ["$gcc"],
      "group": {
        "kind": "build",
        "isDefault": true
      }
    }
  ]
}

```

1. **Create the output folder and save tasks.json:** 1 min.
Save the JSON above to `.vscode/tasks.json` and make sure a `build` folder exists (or create it in Explorer) so `g++.exe` can write `app.exe`.
*Verification:* `.vscode/tasks.json` appears in Explorer with no JSON syntax squiggles.


2. **Run the default build task:** 1 min.
Press `Ctrl+Shift+B` (or run **Tasks: Run Build Task** from the Command Palette).
*Verification:* The Terminal finishes with `Build finished with exit code 0.` and zero `undefined reference` errors.


3. **Run the compiled executable:** 30 sec.
In the integrated Terminal, run `.\build\app.exe`.
*Verification:* Output from `main.cpp` and helper functions in your other `.cpp` files prints together.


### Option 2: Use a `Makefile` with `mingw32-make` (scales better)

If you want incremental rebuilds instead of recompiling every `.cpp` file on every edit, add a `Makefile` in your project root:

```makefile
CXX := C:/msys64/ucrt64/bin/g++.exe
CXXFLAGS := -std=c++20 -g -Wall -Wextra -Iinclude
SRCS := $(wildcard src/*.cpp)
OBJS := $(SRCS:src/%.cpp=build/%.o)
TARGET := build/app.exe

all: $(TARGET)

$(TARGET): $(OBJS)
	$(CXX) $(OBJS) -o $@

build/%.o: src/%.cpp
	if not exist build mkdir build
	$(CXX) $(CXXFLAGS) -c $< -o $@

clean:
	if exist build rmdir /s /q build

```

Then set your `tasks.json` `command` to `C:\\msys64\\ucrt64\\bin\\mingw32-make.exe` (or `make.exe` in MSYS2) with `"args": []`.

### Common multi-file pitfalls

* **Duplicate `main()` definitions:** Only one `.cpp` file in the build may define `int main(`.
* **Header include mismatches:** Put declarations in `.hpp`/`.h` files under `include/` (matching `-I`) and definitions in `.cpp` files; avoid `#include "foo.cpp"`.
* **Stale IntelliSense errors on new headers:** Add your header folder to `includePath` in `.vscode/c_cpp_properties.json`, or run **C/C++: Reset IntelliSense Database**.

## Debug setup
To debug a C++ program built with MinGW in VS Code, create a `.vscode/launch.json` configuration that points `miDebuggerPath` to MSYS2's `gdb.exe`, links `"preLaunchTask"` to your build task from `tasks.json`, and compiles with `-g` so debug symbols are included.

1. **Confirm gdb.exe is installed and -g is enabled:** Prerequisite.
Verify that `C:\msys64\ucrt64\bin\gdb.exe` exists (if not, re-run `pacman -S --needed mingw-w64-ucrt-x86_64-toolchain` in the MSYS2 UCRT64 terminal) and check that your `.vscode/tasks.json` includes `-g` in `args`.
*Verification:* Running `gdb --version` in a new terminal prints a GDB version number without "not found."


2. **Create .vscode/launch.json:** 2 min.
Open the **Run and Debug** view (`Ctrl+Shift+D`), click **create a launch.json file**, choose **C++ (GDB/LLDB)**, and replace its contents with the configuration below (matching `program` to your `tasks.json` output):

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "C++ Launch (GDB)",
      "type": "cppdbg",
      "request": "launch",
      "program": "${workspaceFolder}\\build\\app.exe",
      "args": [],
      "stopAtEntry": false,
      "cwd": "${workspaceFolder}",
      "environment": [],
      "externalConsole": false,
      "MIMode": "gdb",
      "miDebuggerPath": "C:\\msys64\\ucrt64\\bin\\gdb.exe",
      "setupCommands": [
        {
          "description": "Enable pretty-printing for gdb",
          "text": "-enable-pretty-printing",
          "ignoreFailures": true
        }
      ],
      "preLaunchTask": "C/C++: g++.exe build project"
    }
  ]
}

```

*Verification:* `.vscode/launch.json` saves with no red squiggles, and `"C++ Launch (GDB)"` appears in the Run and Debug dropdown.


3. **Set a breakpoint and start debugging:** 1 min.
Click to the left of a line number in your `.cpp` file to place a red breakpoint dot, then press `F5`.
*Verification:* VS Code runs `preLaunchTask`, launches `app.exe`, and pauses at your breakpoint with local variables visible in the **Variables** sidebar.


4. **Step through and inspect state:** As needed.
Use the floating debug toolbar to **Continue** (`F5`), **Step Over** (`F10`), **Step Into** (`F11`), or **Restart** (`Ctrl+Shift+F5`), and watch values in the **Watch** panel or **Debug Console**.
*Verification:* Stepping advances the yellow execution line and updates variable values without terminating early.


### Common MinGW debugging fixes

* **Mismatch on `preLaunchTask` or `program`:** The `"preLaunchTask"` string must match `"label"` in `.vscode/tasks.json` character-for-character, and `"program"` must match the `-o` path (for example, `${fileDirname}\\${fileBasenameNoExtension}.exe` if you stayed on single-file builds).
* **Console `std::cin` input doesn't focus:** Set `"externalConsole": true` (or use `windows-console-launcher` / an external terminal) if your program blocks on keyboard input and the integrated Debug Console feels unresponsive.
* **Breakpoints stay hollow (unverified):** Make sure `-g` is in `tasks.json` and no older `app.exe` is still running and locking the file.

## Debug - Working Examples
launch.json
```json
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
  "version": "0.2.0",
  "configurations": [
    {
      "name": "C++ Launch (GDB)",
      "type": "cppdbg",
      "request": "launch",
      "program": "${workspaceFolder}\\${fileBasenameNoExtension}.exe",
      "args": [],
      "stopAtEntry": false,
      "cwd": "${workspaceFolder}",
      "environment": [],
      "externalConsole": false,
      "MIMode": "gdb",
      "miDebuggerPath": "C:\\mingw\\bin\\gdb.exe",
      "setupCommands": [
        {
          "description": "Enable pretty-printing for gdb",
          "text": "-enable-pretty-printing",
          "ignoreFailures": true
        }
      ],
      "preLaunchTask": "C/C++: g++.exe build active file"
    }
  ]
}
```
