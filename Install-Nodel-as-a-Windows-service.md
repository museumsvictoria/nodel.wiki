The Nodel host can be installed as a service shown by example below.

This uses `C:\MyXYZNodel` as the installation directory.
* Download the [latest release of Nodel JAR](https://github.com/museumvictoria/nodel/releases)

* Download the NT service wrapper files for Nodel (see the [nodel-windows\service](https://github.com/museumvictoria/nodel/tree/master/nodel-windows/service) folder).

* Copy all files into the `C:\MyXYZNodel` directory.

* Retitle the `nodelsvc.exe` & `nodelsvcw.exe` (see note below) executable files into suitable short titles by changing the common prefix, e.g. `MyXYZNodelsvc.exe` & `MyXYZNodelsvcw.exe` respectively.

* Rename the Nodel release JAR file to `nodel.jar`

* Execute the following line:

_For 64-bit systems_

```bat

MyXYZnodelsvc.exe //IS --DisplayName "MyXYZ Nodel" --Startup auto --StartMode jvm --StartClass org.nodel.nodelhost.Service --StartMethod start --StopMode jvm --StopClass org.nodel.nodelhost.Service --StopMethod stop --Classpath C:\MyXYZnodel\nodel.jar --JvmOptions=-XX:MaxPermSize=1024M
```

_For 32-bit systems (which is exactly the same as above except without the last argument)_
```bat

MyXYZnodelsvc.exe //IS --DisplayName "MyXYZ Nodel" --Startup auto --StartMode jvm --StartClass org.nodel.nodelhost.Service --StartMethod start --StopMode jvm --StopClass org.nodel.nodelhost.Service --StopMethod stop --Classpath C:\MyXYZnodel\nodel.jar
```

* Start the newly created service.

## Notes
* `MyXYZnodelsvcw.exe` provides a convenient graphical user-interface to adjust some of the service arguments.

* Apache Commons Daemon procrun full reference - <http://commons.apache.org/proper/commons-daemon/procrun.html>

* For 64-bit systems ensure you're running an equivalent 64-bit Java Runtime Environment version. - <http://www.java.com/en/download/manual.jsp>

* If the service isn't automatically loading on a reboot, enable one or two recovery attempts in the service properties.