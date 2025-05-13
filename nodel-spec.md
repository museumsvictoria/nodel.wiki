# Simple example

## Discovery

Client multicasts[^1]:
```json
{ "discovery": "*", "types": ["tcp", "http"] }
```

Server replies (unicasts) back:
```json
{ "present": ["Node X", "Node Y", "Node Z"], 
  "addresses": ["tcp://192.168.2.10:60223", "http://192.168.2.10:8085/nodes/%NODE%/"] }
```

# Connection

Client creates TCP connection to `192.168.2.10:60223`.

Client sends:
```json
{ "node": "Node X", 
  "actions": [ "Action A", "Action B", "Action C" ],
  "events": ["Event R", "Event S", "Event T" ] }
```

Server confirms with:
```json
{ "node": "Node X", 
  "actions": [ "Action A", "Action B", "Action C" ],
  "events": ["Event R", "Event S", "Event T" ] }
```

## Operation

Client calls Action A:
```json
{ "node": "Node X", "action": "Action A", "arg": 0 }
```
Clients waits for events...

Server sends:
```
{ "node": "Node X", "event": "Event R", "arg": true }
{ "node": "Node X", "event": "Event S", "arg": [1, 2, 3] }
```

# Names
See https://github.com/museumsvictoria/nodel/wiki/Simple-names


[^1]: By default Nodel uses `224.0.0.252`, port **5354**