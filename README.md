# VPinballX.starter
Small tool to start the right VPinballX version depending on the table file

Using a small ini file similar to this one:

``` ini
;A Configuration file for VPinballX.starter
[VPinballX.starter]
;Search for VPinballX.starter.ini files upwards from the table directory (see IniTreeSearch below)
;IniTreeSearch=false
;DefaultVersion when started without any table param.
DefaultVersion=10.80
LogVersions=1
;Window activation ("title", timeout=timeout in seconds)
ActivateWindow="Visual Pinball Player", timeout=10
;cmd files to run before and after a table has been started. Activate here:
PREPOSTactive=false
;The first argument will become the table name, complete command line parameters follow
FirstArgTableName=true
;The filename extension for VPinballX.starter.pre.cmd and tablename.pre.cmd
PREcmdExtension=.pre.cmd
POSTcmdExtension=.post.cmd

;you can have different settings depending on the caller:
;First VPinballX.starter.preexplorer.cmd then VPinballX.starter.pre.cmd
#PREcmdExtension.explorer=.preexplorer.cmd
#POSTcmdExtension.explorer=.postexplorer.cmd

; If the parent process cannot be found (Pinup popper show up as 'anonymous')
#PREcmdExtension.anonymous=.preanon.cmd
#POSTcmdExtension.anonymous=.preanon.cmd

; Add parameters to the command line
AddParameter=-Primary
AddParameter.-play=-Minimized
; Remove parameters from the command line
RemoveParameter=-VR
RemoveParameter.-play=-Windowed

[TableNameExceptions]
;If left string is found in the Table filename
;we will use the right string to add to the version number search
Table Name=x32
Another Table=GL
x32=x32
GL=GL

[VPinballX]
;Default value to be used if not found in the table below.
Default=VPinballX72.exe
;File versions converted to the right VPinballXxx.exe
10.60=VPinballX62.exe
10.70=VPinballX71.exe
10.72=VPinballX72.exe
10.80=VPinballX85.exe
10.80x32=VPinballX85x32.exe
10.80GL=VPinballX85_GL.exe
```

With this information, VPinballX.starter can be used as a replacement for VPinballX.exe.

It works like this:

VPinballX.starter is started with exactly the same parameters as VPinballX.exe.

First it loads the table file and finds out what version it was saved with. Then it takes that information
and looks in the [VPinballX] table above to find out which version of VPinballX.xxx.exe you want to start.

It will then run the VPinballXxx.exe that you have configured with exactly the same parameters.

If you simply double-click the VPinballX.starter without a table, the *DefaultVersion* entry under [VPinballX.starter] will be used.

Or if it cannot find a version stored in the table, it will use the *Default* in [VPinballX].

In this way, the correct table version or the version you have selected will be used.
Each time you start VPinballX.starter, a log entry will be added to VPinballX.starter.log stating which version was used. This can be disabled by setting LogVersions=0.

# Table Name Exceptions
Exceptions to the automated executable search can be defined in the [TableNameExceptions] table.
The Exceptions are either that a string is added to the table filename hinting that this table should use the x32 version instead for example or can be parts of a table filename pointing to the same string.
This string will be added when searched for the executable. 
E.g starting a table needing 10.80 and having an exception "GL" will look for 10.80GL in the VPinballX table.
This is made using pure string handling, there is NO logic behind the strings in the ini file.

# Download

The latest version can always be found under [Releases](https://github.com/JockeJarre/VPinballX.starter/releases) on the right of the github page.
Builds for smaller [issues](https://github.com/JockeJarre/VPinballX.starter/issues), can be found under [Actions](https://github.com/JockeJarre/VPinballX.starter/actions) but you need a github login to access them.

# How to set it up

Copy VPinballX.starter.exe next to your VPinballX.exe files. Double click on VPinballX.starter.exe and follow the instructions.
It will create a template VPinballX.starter.ini that you will need to edit to your liking. 
The values 10.72, 10.80 (10.74 has no specific version saved) and so on all come from the pinball tables saved in different versions of VPinballX.exe.

Normally it should be enough to have two of them, an exception and the two defaults:

``` ini
[VPinballX.starter]
DefaultVersion=10.80

[TableNameExceptions]
x32=x32

[VPinballX]
Default=VPinballX64.exe
10.80x32=VPinballX32.exe
10.80=VPinballX64.exe
10.81=C:\vPinball\VisualPinball10.81\VPinballX_BGFX64.exe
```

Once you are happy with VPinballX.starter.exe, you can rename it to VPinballX.exe;
it will take care of starting the right version independent if you are using Explorer, PinballX, PinballY or Pinup Popper.

# PRE and POST cmd files

The settings PREPOSTactive, PREcmd and POSTcmd can be used to run windows batch cmd files before and after a certain table is opened.
PREcmd can be used to setup the stage for a certain table, loading pictures or whatever comes to mind. And POSTcmd is then used to cleanup afterwards.
As the default settings tells, it will search for a file called <tablename>.pre.cmd and call it if found.
If you start "Blood Machines (VPW 2022).vpx" it will try to find "Blood Machines (VPW 2022).pre.cmd" before starting the table.
After the table has quit, "Blood Machines (VPW 2022).post.cmd" will be searched. It will also search for VPinballX.starter.pre/post.cmd and call it for every table started.
The search is local first: the cmd files are looked for next to the ini in use and next to the table file. When the ini in use is not next to the executable (e.g. a local ini in the table directory), the same file names are additionally searched next to the executable as a last resort.

When VPinballX.starter is triggered it tries to find the process name of the caller. When starting a table from Windows Explorer, the caller is "explorer".
This information can be used to have different PRE and POST scripts depending on the caller:

``` ini
;A Configuration file for VPinballX.starter
[VPinballX.starter]
;cmd files to run before and after a table has been started. Activate here:
PREPOSTactive=false
PREcmdExtension=.pre.cmd
POSTcmdExtension=.post.cmd
;you can have different settings depending on the caller: (Pinup popper show up as ".anonymous")
PREcmdExtension.explorer=.explorerpre.cmd
POSTcmdExtension.explorer=.explorerpost.cmd
```

**Be sure to not start anything in these cmd batch files which block the script!**

# Adding and removing VPX parameters and PATH setting

It is possible to add and remove parameters of the VPX calls by setting certain Configuration options:

``` ini
; Add parameters to the command line
AddParameter=-Primary
AddParameter.-play=-Minimized
; Remove parameters from the command line
RemoveParameter=-VR
RemoveParameter.-play=-Windowed
; Remove a parameter together with a following value (each space separated part is one argument pattern)
RemoveParameter=-screen [0-9]+
; Prepend directories to the PATH for the started VPX process (; separated)
AddPath=C:\Tools\VPX
AddPath.TableSuffix=C:\Tools\VPXSpecial
```

AddParameter on it's own means it is always added independent on other command line options. `AddParameter.-play` means that the parameters are only added if the current command line contain `-play`. The above example set VPX to use the Primary screen and when started as "play", the VPX windows is minimized.

RemoveParameter works the same way, the patterns are **regular expressions** (case insensitive, the whole argument must match) and all matching arguments are removed from the command line before starting VPX, e.g. to drop a parameter the caller (PinballX, Pinup Popper, ...) added. `RemoveParameter` on its own is always removed, `RemoveParameter.-play` only removes when the current command line contains `-play`.

Each space separated part of the value matches one argument. If the first pattern matches, the following patterns are tried against the following arguments, so `RemoveParameter=-screen [0-9]+` removes `-screen` together with a following number. Parameters are added and removed in the order the options appear in the ini file. Be careful with broad patterns like `.*\.vpx`, they also match the table filename and VPX would start without a table.

AddPath works the same way but amends the PATH environment of the started VPX process instead. `AddPath` on its own is always prepended, `AddPath.<text>` is only prepended when the table filename contains `<text>`.

Both settings can also be placed in a version specific section `[VPinballX.starter.10.8.1]`, where `10.8.1` is the file version (Major.Minor.Build) of the selected VPinballX.exe (not the table version). The compact form `[VPinballX.starter.10.81]` works as well. Lookup order is full form, then compact form, then `[VPinballX.starter]`:

``` ini
[VPinballX.starter.10.8.1]
AddParameter=-First
AddPath=C:\Temp
```

# Local ini in table directory

If a table file is given, VPinballX.starter first looks for `VPinballX.starter.ini` in the table directory. If found it is used, otherwise the `VPinballX.starter.ini` next to the exe is used as fallback.
This makes it possible to use a completely different VPX version for tables in a directory. e.g. VR or to start a later version of VPX.

With `IniTreeSearch=true` in the ini next to the exe, the search walks upwards from the table directory: the first `VPinballX.starter.ini` found (table directory first, then each parent directory) takes over all settings. The ini next to the exe is only used when nothing is found in the tree. This is useful when tables are spread over a deep folder structure and a higher level ini should apply to all of them, e.g. one ini for everything below `Tables\`. The found ini is used as is (no merging with the exe ini), so it must be complete.

# ScrollLock and NumLock ini support

The keyboard state at startup can switch the config or the selected exe via `ActivateConfig` and `ActivateSetting` under `[VPinballX.starter]`. Supported keys are `NumLock`, `ScrollLock`, `CapsLock`, `LeftShift`, `RightShift`, `LeftCtrl` and `RightCtrl`. Pressed Shift/Ctrl keys take priority over the toggle keys.

``` ini
[VPinballX.starter]
ActivateConfig.ScrollLock=VPinballX.starter.ScrollLock.ini (relative to the ini in use)
ActivateSetting.RightShift=RightShiftVR
```

`ActivateConfig.<key>` switches to a different ini file (resolved next to the ini in use, i.e. table directory if that one was selected, otherwise exe directory). `ActivateSetting.<key>` appends a suffix to the `[VPinballX]` and `[TableNameExceptions]` section lookup, e.g. `RightShiftVR` uses `[VPinballX.RightShiftVR]` and `[TableNameExceptions.RightShiftVR]`:

``` ini
[TableNameExceptions.RightShiftVR]
Table Name=x64

[VPinballX.RightShiftVR]
Default=VPinballXVR.exe
```
