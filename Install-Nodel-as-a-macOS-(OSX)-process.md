# Install Nodel as a macOS process

This guide covers installing Nodel as a background service on macOS Sequoia (15.x) and later.

## Prerequisites

- **Homebrew** - Install from [brew.sh](https://brew.sh) if not already installed
- **Java 21** - Install via Homebrew:
  ```sh
  brew install openjdk@21
  ```

  After installation, run the symlink command that Homebrew displays:
  ```sh
  sudo ln -sfn /opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-21.jdk
  ```

  Verify the installation:
  ```sh
  java --version
  ```

## Installation

### 1. Download Nodel

Either download the [latest Nodel JAR](https://github.com/museumsvictoria/nodel/releases) manually from GitHub releases, or use the command line with `jq` (`brew install jq`):

```sh
curl -sL https://api.github.com/repos/museumsvictoria/nodel/releases/latest \
  | jq -r '.assets[0].browser_download_url' \
  | xargs curl -LO --output-dir ~/Downloads
```

### 2. Create Nodel directory and copy files

```sh
sudo mkdir -p /Library/Nodel
sudo cp ~/Downloads/nodelhost-*.jar /Library/Nodel/nodel.jar
```

### 3. Set permissions

```sh
sudo chown -R root:wheel /Library/Nodel
```

### 4. Test Nodel

Before setting up the service, verify Nodel runs correctly:

```sh
cd /Library/Nodel
sudo java -jar nodel.jar
```

You should be able to view the Nodel interface in a browser at:
```
http://localhost:8085/
```

Press `Ctrl+C` to stop the test.

## Setting up the launchd service

### 1. Create the plist file

```sh
sudo nano /Library/LaunchDaemons/org.nodel.plist
```

Add the following content:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>Label</key>
    <string>org.nodel</string>
    <key>ProgramArguments</key>
    <array>
      <string>/bin/sh</string>
      <string>-c</string>
      <string>tail -f /dev/null | /usr/bin/java -jar /Library/Nodel/nodel.jar</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>WorkingDirectory</key>
    <string>/Library/Nodel</string>
    <key>KeepAlive</key>
    <true/>
    <key>StandardOutPath</key>
    <string>/Library/Nodel/nodel.log</string>
    <key>StandardErrorPath</key>
    <string>/Library/Nodel/nodel-error.log</string>
  </dict>
</plist>
```

### 2. Load the service

```sh
sudo launchctl load -w /Library/LaunchDaemons/org.nodel.plist
```

### 3. Verify it's running

```sh
sudo launchctl list | grep nodel
```

You should see `org.nodel` in the output. The Nodel interface should now be available at `http://localhost:8085/`.

## Managing the service

**Stop the service:**
```sh
sudo launchctl unload /Library/LaunchDaemons/org.nodel.plist
```

**Start the service:**
```sh
sudo launchctl load /Library/LaunchDaemons/org.nodel.plist
```

**View logs:**
```sh
tail -f /Library/Nodel/nodel.log
tail -f /Library/Nodel/nodel-error.log
```

## Configuration (optional)

Nodel can be configured using a `bootstrap.json` file in the working directory. This is useful for multi-homed machines (multiple network interfaces) or customising ports and paths.

Create the file:
```sh
sudo nano /Library/Nodel/bootstrap.json
```

Example configuration:
```json
{
  "nodelHostPort": 8085,
  "nodelRoot": "nodes",
  "networkInterface": "en0"
}
```

Common options:
- **nodelHostPort** - Web interface port (default: 8085)
- **nodelRoot** - Directory for node configurations (default: "nodes")
- **networkInterface** - Limit Nodel to a specific interface (e.g., "en0", "en1")
- **disableAdvertisements** - Set to `true` to disable mDNS/Bonjour announcements

After creating or modifying `bootstrap.json`, restart the service:
```sh
sudo launchctl unload /Library/LaunchDaemons/org.nodel.plist
sudo launchctl load /Library/LaunchDaemons/org.nodel.plist
```

## Troubleshooting

If Nodel fails to start, check the error log:
```sh
cat /Library/Nodel/nodel-error.log
```

Common issues:
- **Port already in use** - Another process may be using port 8085
- **Java not found** - Ensure the Homebrew symlink was created correctly
- **Permission denied** - Verify ownership with `ls -la /Library/Nodel/`

---

That's it, you're done! Test if it survives a reboot and then buy yourself a beer.

<img src="https://media.giphy.com/media/ietk9bNd6xIsOdXJHo/giphy.gif" width="200" alt="Cheers!">