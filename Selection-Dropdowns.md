# A Dropdown style selection list can have fixed or dynamic values.

<img width="746" height="363" alt="selection" src="https://github.com/user-attachments/assets/c892642b-2634-41f9-b0f2-8795906634f0" />


## Example with fixed values, specified in the xml item value tags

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


_script.py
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


