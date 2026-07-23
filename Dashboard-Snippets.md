> [!TIP]
> A place to share tips and tricks, code snippets for Nodel Dashboards. Also see Example Dashboards in front end recipe.

> [!IMPORTANT]
> To Add list: 
- Status Levels / Colours, 
- Meters
- Dynamic Dropdowns (Router Sources/Playlists)
- Auto Binding code
- Multiple Actions on one button code
- ability to be able to select text code
- Grids
- GIFs
- QR Codes (covered in example dashboard)
- column sizing
- custom ccs icons (screen up/down)
- backgound images / tiling
- logos on header
- parameter screen on dashboards


## Page Groups
Use **pagegroup** to group pages, creates a dropdown selection, handy for when you have heaps of pages on a dashboard!

```xml
<pagegroup title='L2 Meeting Room Switches'>
  <page title='Fountain Lakes'>
    ...
 </page>
 <page title='Darkwood'>
    ...
 </page>
</pagegroup>
```

![pagegroups](https://github.com/user-attachments/assets/3b3fb253-c571-4789-8471-7da4da548dce)

## XML Comments syntax

`<!-- This is an XML comment -->`
> [!WARNING]
> The sequence **'--'** is not allowed within the content of an XML comment, as it can prematurely terminate the comment._
 


## Groups / Text
```xml
<group>
<text>
Group tag will place element in a visual group. Text tag is good practice, and could be dynamically controlled.
Works well with background images and transparency 
</text>
</group>
```

## Image Blur
Being able to blur an img tag, until hovered over or touched, as a basic privacy filter for meeting room screenshots.

![css_blur](https://github.com/user-attachments/assets/7aa968ec-ee67-4d9a-ac2e-ea826dfebdff)
![css_unblur](https://github.com/user-attachments/assets/ec190a26-b3f2-4963-a75d-142c1454351b)



_css/custom.css_
```css
/* Apply initial blur to images, img-responsive for event images */
img.img-responsive {
  filter: blur(5px);
  transition: filter 0.3s ease; /* Smooth transition */
}

/* Remove blur on hover */
img:hover {
filter: blur(0);
}
```

## AdminEnabled Pin Locks

```xml
<button join="AdminEnabled" confirm="code" arg="true" showevent="AdminDisabled">
  <icon lib="fa" size="3" type="lock" style="fas block" />
</button>
<button join="AdminEnabled" arg="false" showevent="AdminEnabled">
  <icon lib="fa" size="3" type="lock-open" style="fas block" />
</button>
```

![pinLocked](https://github.com/user-attachments/assets/ca33bd16-e225-48ed-ba8d-08867b58bcd8)
![pinLockcode](https://github.com/user-attachments/assets/d4095755-743e-4787-8518-8e9fef836e69)
![pinunlock](https://github.com/user-attachments/assets/fbbe5681-0756-42fa-8382-4343691b0dd0)

_custom_lockout.py_
```python
local_event_ConfirmCode = LocalEvent({ "schema": { "type": "string" }})

RESET_INT = 1 # mins

local_event_AdminEnabled = LocalEvent({ "schema": { "type": "boolean" }})
local_event_AdminDisabled = LocalEvent({ "schema": { "type": "boolean" }})

@after_main
def resetAdminSession():
  local_event_AdminEnabled.emit(False)
  local_event_AdminDisabled.emit(True)
  timer_admin.stop()

timer_admin = Timer(resetAdminSession, RESET_INT*60, stopped=True) # every 10 minutes

@local_action({})
def AdminEnabled(arg):
  console.info('Admin Enabled %s' % arg)
  local_event_AdminEnabled.emit(arg)
  local_event_AdminDisabled.emit(not arg)
  timer_admin.setInterval(RESET_INT*60)
  timer_admin.start()
```

## Confirm 
_Are you sure you would like to continue?_
```xml
<partialswitch join='DEVICE_THAT_MIGHT_CAUSE_DAMAGE Power' confirm='true' />
```
![confirm](https://github.com/user-attachments/assets/0c054271-a438-48b2-8d31-8ba97073ef58)


## Hyperlinks + Landing Nodes
_inc specifiying a particular xml frontend/dashboard file (note &****amp;**** required to literal ampersand in xml)
```xml
<link url='http://<URL>/nodes/landing/goto?node<NODE NAME>&amp;suffix=frontend.xml'>Frontend.xml</link>
<link url='http://<URL>/nodes/landing/goto?node<NODE NAME>'>Main page</link>
```