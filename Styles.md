###Toggle Switch
![toggle on](http://s14.postimg.org/qtxinltjx/Screen_Shot_2016_03_12_at_6_03_18_PM.png)
![toggle off](http://s22.postimg.org/gyn60wt8d/Screen_Shot_2016_03_12_at_6_01_29_PM.png)

####html:
```html
<div class="toggle-switch true">
    <div class="bubble"></div>
</div>
```

if you want the default value to be false then put a `false` class on the toggle-switch otherwise put a `true` class on it.

if you want text in the toggle then you can add true and false text:
```html
<div class="toggle-switch true">
    <div class="bubble"></div>
    <div class="text-true">Yes</div>
    <div class="text-false">No</div>
</div>
```