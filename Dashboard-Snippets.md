A place to share tips and tricks, code snippets for Nodel Dashboards
Also see Example Dashboards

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
/* Apply initial blur to images */
img {
filter: blur(5px);
transition: filter 0.3s ease; /* Smooth transition */
}

/* Remove blur on hover */
img:hover {
filter: blur(0);
}
```


