The [latest Nodel JAR](https://github.com/museumvictoria/nodel/releases) contains entry-points to allow use with JSVC.

First, download the latest version of the 
[Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) (not JRE!)

Copy Nodel files into place. Replace <nodelversion> with your nodel version.
```sh
sudo mkdir /Library/Nodel
sudo cp nodelHost-<nodelversion>.jar /Library/Nodel/nodel.jar
```

[Download JSVC](https://commons.apache.org/proper/commons-daemon/download_daemon.cgi) from Apache, then extract the files

```sh
tar -xvf commons-daemon-1.0.15-src.tar.gz
```
If Java 7 is in use, at the time of writing, [two files require patching](https://issues.apache.org/jira/browse/DAEMON-281) before jsvc is compiled.

Compile JSVC (or use pre-compiled binary)
*[Apple Developer Tools required](https://developer.apple.com/xcode/), with [command-line tools enabled](http://stackoverflow.com/questions/9329243/xcode-4-4-command-line-tools)*
```sh
cd common-daemon-1.0.15-src/src/native/unix
./configure --with-java=/System/Library/Frameworks/JavaVM.framework
make
sudo cp jsvc /Library/Nodel
```
*NOTE* when running ./configure you are prompted to download the compiler required. An apple GUI dialog comes up and super helpfully installs it for you. Then simply rerun the ./configure command and make and the jsvc binary should be generated.

Set correct permissions
```sh
sudo chown -R root:wheel /Library/Nodel
```

Run on the console(for testing):
Java 6
```
sudo /Library/Nodel/jsvc -server -cwd /Library/Nodel -home /System/Library/Java/JavaVirtualMachines/1.6.0.jdk/Contents/Home -pidfile /var/run/jsvc.pid -cp /Library/Nodel/nodel.jar org.nodel.nodelhost.Service
```
Java7
```sh
sudo /Library/Nodel/jsvc -server -cwd /Library/Nodel -home /Library/Java/JavaVirtualMachines/jdk1.7.0_45.jdk/Contents/Home -pidfile /var/run/jsvc.pid -cp /Library/Nodel/nodel.jar org.nodel.nodelhost.Service
```
Java8
```sh
sudo /Library/Nodel/jsvc -server -cwd /Library/Nodel -home /Library/Java/JavaVirtualMachines/jdk1.8.0_60.jdk/Contents/Home -pidfile /var/run/jsvc.pid -cp /Library/Nodel/nodel.jar org.nodel.nodelhost.Service
```
*NOTE* edit java version above based on your particular release and what is installed under "javavirtualmachines" directory

After running this test, you should be able to view Nodel in a browser. (Default port is 8085)
```
http://<nodel_server_ip>:8085/
```

If the computer is multi-homed (has two or more active network interfaces) then you will need to create a bootstrap.json file before proceeding. This is most likely the case as all mac's come with wireless network cards, and it even seems to count lo0 as an "active network interface". Check _example_bootstrap.json for details. An example has also been provided below. The funny looking XXXXXXX type letters and numbers that is immediately following the "hardwareAddr" string. EXAMPLE:

```{
```    "networkInterface": "ACYIC2Oq",
```}



Create daemon startup script:
```sh
sudo nano /Library/Nodel/daemon.sh 
```
```sh
#!/bin/sh

# Setup variables
EXEC="/Library/Nodel/jsvc"
CWD="/Library/Nodel"
# Comment/uncomment java version below
# Java 6
#JAVA_HOME="/System/Library/Java/JavaVirtualMachines/1.6.0.jdk/Contents/Home"
# Java 7
# JAVA_HOME="/Library/Java/JavaVirtualMachines/jdk1.7.0_45.jdk/Contents/Home"
# JAVA 8
JAVA_HOME="/Library/Java/JavaVirtualMachines/jdk1.8.0_60.jdk/Contents/Home"
CLASS_PATH="/Library/Nodel/nodel.jar"
CLASS=org.nodel.nodelhost.Service
USER=root
PID=/var/run/jsvc.pid

do_exec() {
    $EXEC -server -cwd $CWD -home $JAVA_HOME -cp $CLASS_PATH -pidfile $PID $CLASS
}

do_stop() {
    $EXEC -stop -server -cwd $CWD -home $JAVA_HOME -cp $CLASS_PATH -pidfile $PID $CLASS
}

echo "Starting Nodel"
do_exec "&"

trap shutdown HUP INT QUIT ABRT KILL ALRM TERM TSTP

echo "Waiting for `cat $PID`"
while ps -p `cat $PID` > /dev/null; do sleep 1; done
```

Set execute permissions:
```sh
sudo chmod a+x /Library/Nodel/daemon.sh
```

Create Plist file:
```sh
sudo nano /Library/LaunchDaemons/org.apache.commons.jsvc.plist
```
```xml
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

