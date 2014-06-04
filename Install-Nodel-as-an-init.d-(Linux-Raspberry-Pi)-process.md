The latest Nodel JAR contains entry-points to allow use with JSVC.

Copy Nodel files into place. Replace <nodelversion> with your nodel version.
```
sudo mkdir /opt/nodel
sudo cp nodelHost-<nodelversion>.jar /opt/nodel/nodel.jar
```

Install JSVC

```
sudo apt-get install jsvc
```

Test for installation of Java (comes with new Raspbian builds)
```
java -version
```

If you do not see the Java version number, install Java.
```
sudo apt-get update && sudo apt-get install oracle-java7-jdk
```

Repeat the test above to verify installation.

Run on the console(for testing):
```
sudo /usr/bin/jsvc -server -cwd /opt/nodel -home /usr/lib/jvm/jdk-7-oracle-armhf -pidfile /var/run/jsvc.pid -cp /opt/nodel/nodel.jar:/usr/share/java/commons-daemon.jar org.nodel.nodelhost.Service
```

After running this test, you should be able to view Nodel in a browser.

If the computer is multi-homed (has two or more active network interfaces) then you will need to create a bootstrap.json file before proceeding. Check _example_bootstrap.json for details.

Create daemon startup script:
```
sudo nano /etc/init.d/nodel 
```
```
#!/bin/sh

# Setup variables
EXEC="/usr/bin/jsvc"
CWD="/opt/nodel"
JAVA_HOME="/usr/lib/jvm/jdk-7-oracle-armhf"
CLASS_PATH="/opt/nodel/nodel.jar":"/usr/share/java/commons-daemon.jar"
CLASS=org.nodel.nodelhost.Service
USER=root
PID=/var/run/jsvc.pid

do_exec() {
    $EXEC -server -cwd $CWD -home $JAVA_HOME -cp $CLASS_PATH -pidfile $PID $CLASS
}

function shutdown() {
    do_exec "-stop"
}

echo "Starting Nodel"
do_exec "&"

trap shutdown HUP INT QUIT ABRT KILL ALRM TERM TSTP

echo "Waiting for `cat $PID`"
while ps -p `cat $PID` > /dev/null; do sleep 1; done
```

Set execute permissions:
```
sudo chmod a+x /etc/init.d/nodel
```

Create Plist file:
```
sudo nano /Library/LaunchDaemons/org.apache.commons.jsvc.plist
```
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC -//Apple Computer//DTD PLIST 1.0//EN http://www.apple.com/DTDs/PropertyList-1.0.dtd >
<plist version="1.0">
  <dict>
    <key>Disabled</key>
    <false/>
    <key>Label</key>
    <string>org.apache.commons.jsvc</string>
    <key>ProgramArguments</key>
    <array>
      <string>/Library/Nodel/daemon.sh</string>
      <string>start</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>WorkingDirectory</key>
    <string>/Library/Nodel</string>
    <key>KeepAlive</key>
    <true/>
  </dict>
</plist>
```

Load Plist
```
sudo launchctl load -w /Library/LaunchDaemons/org.apache.commons.jsvc.plist
```