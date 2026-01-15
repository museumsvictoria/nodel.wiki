<img width="746" height="363" alt="selection" src="https://github.com/user-attachments/assets/c892642b-2634-41f9-b0f2-8795906634f0" />


A Dropdown style selection list can have fixed or dynamic values.

Example with fixed values, specified in the xml Values

```
<page title='Testing'>  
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
