# Text formatting 
## Groups / Text

<group>
<text>
Group tag will place element in a visual group. Text tag is good practice, and could be dynamically controlled.
Works well with background images and transparency 
</text>
</group>


## Custom CSS

### Blur
Being able to blur an img tag, until hovered over or touched, as a basic privacy filter for meeting room screenshots. 

`/* Apply initial blur to images */`
`img {`
`filter: blur(5px);`
`transition: filter 0.3s ease; /* Smooth transition */`
`}`

`/* Remove blur on hover */`
`img:hover {`
`filter: blur(0);`
`}`



See Example Dashboards 