Later release packages include a batch script (`install_as_service.bat`) to install the Windows service wrapper for Nodel.

To use it, see `service` folder within the latest Nodel release package - see [releases](https://github.com/museumsvictoria/nodel/releases).

### Example usage:
* Download ZIP package and extract into desired folder, e.g. `C:\NodelHost`
* `C:\NodelHost` should contain:
  * `service` folder
  * `nodelhost-___-revXYZ.jar` file
* launch `install_as_service.bat` from the `service` folder and follow steps on screen
* browse http://localhost:8085

### Manual registration:

 * Execute the following line:

```
MyXYZnodelsvc.exe //IS --DisplayName "MyXYZ Nodel" --Startup auto --StartMode jvm --StartClass org.nodel.nodelhost.Service --StartMethod start --StopMode jvm --StopClass org.nodel.nodelhost.Service --StopMethod stop --Classpath C:\MyXYZnodel\nodel.jar
```

* _For 64-bit systems running Java 7 or below add this flag_ `--JvmOptions=-XX:MaxPermSize=1024M`

#### References
* Apache Commons Daemon procrun full reference.
  - <http://commons.apache.org/proper/commons-daemon/procrun.html>
* For 64-bit systems, make sure you're running an equivalent 64-bit Java Runtime Environment version. Use `java -version -d64` to check.
  - <https://adoptopenjdk.net/> 
  - <http://www.java.com/en/download/manual.jsp>