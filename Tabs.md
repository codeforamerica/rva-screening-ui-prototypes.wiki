Tabs can be used throughout the application. They look like tabs on desktop and will collapse into a dropdown element on mobile, which uses the value as a hyperlink when the `select` element changes.

```HTML
<nav class="nav_tabs">

  <div class="tabs">
    <a href="/an_option_url" class="tab tab_active"><i class="fa fa-list"></i> AN OPTION</a>
    ...
  </div>

  <select class="tabs_dropdown" onchange="location = this.options[this.selectedIndex].value;">
    <option value="/an_option_url">AN OPTION</option>
    ...
  </select>
  
</nav>
```

