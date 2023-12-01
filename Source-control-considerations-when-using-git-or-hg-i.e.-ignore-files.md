### Example 'ignore' files ###
**.gitignore** file:
```
# typical large binaries
*.jar
*.zip
*.exe
*.7z
*.gz

 # source control or development tools related
.hg
.hgignore

# Nodel Host dynamic files
.lastHTTPPort
_instance.lock
_lastError.txt
.version

# Nodel Host embedded content
webui_cache

# Script metadata or example files
*_example*
*_backup*
*_schema*

# Ignored nodes
nodes/_*

# Script dynamic files
*.class
.nodel/

# official recipes git repo
nodel-official-recipes/

# node.js remnants
node_modules/

# anything logging
*.log
/log/*
/logs/*

# any JVM crash dumps will be included
# e.g. hs_err_pid*.log (covered above), Snap._____.trc, core.____.dmp, heapdump._____.phd, javacore._____.txt
javacore*.txt
heapdump*.phd
*.dmp
*.trc

```

**.hgignore** file (not common anymore, unsupported)
```
syntax: glob

# typical large binaries
*.jar
*.exe
*.zip
*.7z

 # other source control or development tools related
.git
.gitignore

# Nodel Host dynamic files
.lastHTTPPort
_instance.lock
_lastError.txt
.version

# Nodel Host embedded content
webui_cache

# Script metadata or example files
*_backup*
_*example*
_*schema*

# Script dynamic files
*.class
.nodel/

# official recipes git repo
nodel-official-recipes/

# any JVM crash dumps
hs_err_pid*.log

```
