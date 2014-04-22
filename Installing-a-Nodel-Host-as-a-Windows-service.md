The Nodel host can be installed as a service shown by example below.

This uses `C:\MyXYZNodel` as the installation directory.

* Download the NT service wrapper for Nodel (location pending).

* Copy all files into the `C:\MyXYZ` directory.

* retitle the `nodelsvc.exe` executable file into suitable short titles, e.g. `MyXYZNodelsvc.exe`

```bat

MyXYZnodelsvc.exe //IS --DisplayName "MyXYZ Nodel" --Startup auto --StartMode jvm --StartClass org.nodel.nodelhost.Service --StartMethod start --StopMode jvm --StopClass org.nodel.nodelhost.Service --StopMethod stop --Classpath C:\MyXYZnodel\nodel.jar
```

## Note
* `MyXYZnodelsvcw.exe` provides a convenient user-interface to adjust some of the service arguments.