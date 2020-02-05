_Documentation in progress..._

## STEP 1 - NAME YOUR COMPUTER
* use a sensible naming convention

## STEP 2 - GET A COPY OF BOOTSTRAPPER
Pick from one of three convenient ways, including:
* copy the batch file using standard Windows Explorer² methods remembering to Unblock any security restrictions OR
* use `notepad.exe`, copy-n-paste text and create `nodel-init-bootstrap.bat` OR
* downloaded via browser, e.g. `http://NODEL_SERVER:8088/nodes/landing/nodel-init-bootstrap.bat` 

**NOTE:** 
* Place the batch file in intended Nodel home directory, e.g. `C:\Nodel\nodel-init-bootstrap.bat` might be standard
* **Unblock** if necessary (right-click & see **Properties**)

## STEP 3 - LAUNCH
* double-click batch file OR run from command prompt
* if Shell Swap required, launch with Admin rights, e.g. **Run as administrator**
* _optional_ If third-party application is known, use first argument as entry-point, e.g. `> nodel-init-bootstrap.bat D:\MyFunkyContent\MyFunkyContent.exe`
   - NOTE: argument is optional. App Launcher config can be done at any time post-installation.

---

## Benefits
1) Fast, low impact, portable installer with useful feedback
2) Centralised custom installation
3) Centralised hosting of any binary dependencies (Internet not required)
4) Version management (effectively auto-update)
5) Highly customisable

## Assumptions
Blank Windows 10 Installation, nothing else.
 * For local deployment, Internet not required

## General operation and outcomes
1. downloads¹ any targeted Java JDK version
2. downloads¹ any targeted Nodel version
3. downloads¹ any other any targeted dependencies
4. Windows PC node created and intelligently named e.g. **MM-2-07 - Windows PC (Intel Core i7-7700HQ CPU 2.80GHz by GIGABYTE)**
5. Application Launcher node created and intelligently named with ProcessSandbox 
6. Launch shortcut added to **Start Menu/Startup**
7. Explorer Shell swapped (using `WINLOGON/Shell` registry)
8. other steps can be easily added

Just one tiny batch file, `nodel-init-bootstrap.bat`, is required that bootstraps a much larger installation program/script.

That bootstrapper is hosted on a Nodel server called `nodel-init-bootstrap.bat`, conveniently hosted via a reasonably permanent node, say `Landing` on a port, say 8088.

### Why a batch file?
Convenience, portability, simplicity of operation and understandability.

-------
¹ Large downloads will be cached

² Any familiar method applies, e.g. via USB Drive, Remote Desktop, VNC, TeamViewer, etc.
