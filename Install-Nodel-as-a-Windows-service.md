Later release packages include a batch script (`install_as_service.bat`) to install the Windows service wrapper for Nodel.

To use it, see `service` folder within the latest Nodel release package - see [releases](https://github.com/museumsvictoria/nodel/releases).

Example usage:
* Download ZIP package and extract into desired folder, e.g. `C:\NodelHost`
* `C:\NodelHost` should contain:
                 * `service` folder
                 * `nodelhost-___-revXYZ.jar` file
* launch `install_as_service.bat` from the `service` folder and follow steps on screen
* browse http://localhost:8085

## Notes
* Apache Commons Daemon procrun full reference - <http://commons.apache.org/proper/commons-daemon/procrun.html>
* For 64-bit systems, make sure you're running an equivalent 64-bit Java Runtime Environment version. - <http://www.java.com/en/download/manual.jsp>
   * use `java -version -d64` to check