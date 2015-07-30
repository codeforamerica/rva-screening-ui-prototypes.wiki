```HTML
{% from "form_field_macros.html" import render_field %}

<div class="form_multiform_wrapper">

  <!-- loop through each address and add a .form_multiform -->
  {% for entry in form.addresses %}
  <div class="form_multiform form_multiform_read">
    <div class="multiform_content">
      <div class="multiform_content_fields">
        <!-- render form fields here -->
      </div>
      <div class="multiform_content_readonly">
        <!-- render the read-only information here -->
        <span class="multiform_item"></span>
      </div>
    </div>
    <!-- form edit/remove controls -->
    <div class="multiform_controls">
      <button type="button" class="button button_brightgreen button_inverse multiform_control multiform_control_edit"><i class="fa fa-pencil"></i></button>
      <button type="button" class="button button_red button_inverse multiform_control multiform_control_remove"><i class="fa fa-trash"></i></button>
    </div>
  </div>
  {% endfor %}

  <!-- prepared form for user to enter -->
  {% with %}
    {% set entry = form.addresses.append_entry() %}
  <div class="form_multiform form_multiform_new" id="YOUR_CUSTOM_ID">
    <div class="multiform_content">
      <div class="multiform_content_fields">
        <div class="form_row">
          {{ render_field(entry.address1) }}
          {{ render_field(entry.address2) }}
        </div>
        <div class="form_row">
          {{ render_field(entry.city) }}
          {{ render_field(entry.state) }}
          {{ render_field(entry.zip_code) }}
        </div>
        {{ render_field(entry.address_description) }}
      </div>
    </div>
    {% endwith %}
    
    <div class="multiform_controls">
      <button type="button" class="button button_brightgreen button_inverse multiform_control multiform_control_edit"><i class="fa fa-pencil"></i></button>
      <button type="button" class="button button_red button_inverse multiform_control multiform_control_remove"><i class="fa fa-trash"></i></button>
    </div>
  </div>

</div>

<button data-clone-id="YOUR_CUSTOM_ID" class="button button_red button_small multiform_control_add"><i class="fa fa-plus"></i> Add new ...</button>
<div class="cf"></div>
```