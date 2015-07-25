**Checkbox**

```HTML
<label class="field_checkbox">
  <input type="checkbox" class="text" value="1" name="services" checked="true">
  <span class="field_checkbox_content">
    <span class="field_checkbox_content_title">Checked</span>
  </span>
</label>
```

**Checkbox with content**

This uses the `.checkbox_extra` class.

```HTML
<label class="field_checkbox checkbox_extra">
  <input type="checkbox" class="text" value="1" name="services" checked="true">
  <span class="field_checkbox_content">
    <span class="field_checkbox_content_title">Daily Planet</span>
    <span class="field_checkbox_content_text">Lorem ipsum dolor sit amet, consectetur <a href="#">adipisicing</a> elit, sed do eiusmod</span>
  </span>
</label>
```

Current color classes, to be added to the top-level `.field_checkbox` class. `.checkbox_blue`, `.checkbox_red`, and `.checkbox_green`