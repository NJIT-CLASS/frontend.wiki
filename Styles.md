###Toggle Switch
![toggle on](http://s14.postimg.org/qtxinltjx/Screen_Shot_2016_03_12_at_6_03_18_PM.png)
![toggle off](http://s22.postimg.org/gyn60wt8d/Screen_Shot_2016_03_12_at_6_01_29_PM.png)

####html:
```html
<div class="toggle-switch true">
    <div class="bubble"></div>
</div>
```

If you want the default value to be false then put a `false` class on the toggle-switch otherwise put a `true` class on it.

If you want text in the toggle then you can add true and false text:
```html
<div class="toggle-switch true">
    <div class="bubble"></div>
    <div class="text-true">Yes</div>
    <div class="text-false">No</div>
</div>
```

If you put text in the toggle then you will probably want to change the width of the toggle. In the current page's style sheet put a rule like this with the width you want:
```css
.toggle-switch {
     width: 75px;
}
```

When you want to access it's value the you can just access the `data-value` attribute of the element (it is `true` or `false`).