# A Dropdown style selection lists could have simple fixed or dynamic values.

<img width="746" height="363" alt="selection" src="https://github.com/user-attachments/assets/c892642b-2634-41f9-b0f2-8795906634f0" />


## Example with fixed values

The dropbox selection values are specified using the xml item value tags

_index.xml_
```
<page title='Selection Demo'>  
  <row>
      <column sm="3">
        <subtitle>Enter Preset Selection</subtitle>
        <select event="presetSelection" action="presetSelection" class="btn-default">
          <item value="5001">5001 High</item>    
          <item value="5002">5002 Medium</item>    
          <item value="5003">5003 Low</item> 
        </select>
      </column>
      <column sm="2">
        <subtitle>presetSelection:</subtitle>
        <field event="presetSelection"></field>
      </column>
  </row>
  </page>
```

>[!TIP]
>By using a string type with 'enum' values, these values become selections on the nodel Action & Events section also.
>Otherwise an Integer type will give a number selection.
<img width="1123" height="322" alt="selection2" src="https://github.com/user-attachments/assets/328e6a28-2d99-41f1-9fbb-7bbf618bdbbb" />

<img width="1101" height="239" alt="selection3" src="https://github.com/user-attachments/assets/f6a756cc-7261-47e7-b160-29490e18ba56" />


_script.py_
```
#@local_action({'group': 'Presets', 'schema': {'type': 'string', 'enum': ['5001', '5002', '5003']}})
@local_action({'group': 'Presets', 'schema': {'type': 'integer'}})
def presetSelection(arg):
  console.info('presetAction: [%s]' % arg)
  local_event_presetSelection.emit(arg) # update event for feedback
  selectPreset.call(arg)

@local_action({'group': 'Presets','order': next_seq()})
def selectPreset(arg):
  console.info('selectPreset arg: [%s]' % arg)
  # do something cool 
```


## Example with dynamic values

The dropbox selection values are specified using the data='xxx' event object
Sound Track Your Brand music playlists example:

_index.xml_
```
<dynamicselect class='btn-default' data='AccountPlaylist' event='Zone2CurrentPlaylist' action='Zone2PlaylistSelected'/>
```

<img width="277" height="402" alt="STYB" src="https://github.com/user-attachments/assets/b2bbeba8-d800-4b76-8644-0c79b168dd9f" />



> [!NOTE]
> If this Dynamic Selection dropdown is on a dashboard other than the same node, then the data array object event will need to be binded to the remote node that data comes from
> In this case, the Remote Event account playlist items come from the local event 'AccountPlaylist' in this 'ACMI BGM Player Zone 1' node

The custom code is added to the dashboard code to fetch that remote event and make it available to the dashboard.
_reminder! don't forget to restart the node when editing custom scripts_

_custom_getAccountData.py_
```
local_event_AccountPlaylist = LocalEvent({'group': 'Account Playlist', 'schema': {'type': 'string'}})

def remote_event_REAccountPlaylist(arg): # get playlists
  console.info('AccountPlaylist: remote arg: [%s]' % arg)
  local_event_AccountPlaylist.emit(arg)
```
<kbd>
<img width="875" height="82" alt="bindings" src="https://github.com/user-attachments/assets/571d43e2-43f6-4408-affb-f0eaa04a8382" />
</kbd>

The Data itself is obtained with this code snippet, as an example of the syntax required for the the array object. 

```
    # refresh available playlist
    music_library = get_music_library()
    playlist = music_library['data']['account']['musicLibrary']['playlists']['edges']
    lookup_local_event('AccountPlaylist').emit(
        [{'key': item['node']['id'], 'value': item['node']['name']} for item in playlist]
    )
```
And looks like this in the Actions & Signals section:

<img width="559" height="658" alt="STYB_account_data" src="https://github.com/user-attachments/assets/9f824c34-5e64-4733-9551-75ca08104de4" />
