In order to add a map to the page, you must include two HTML elements with specific information: a `.location` element with specific data attributes, and a `#service-map` element for the visual map to be placed into the DOM.

The separation of elements allows for `.location` elements to be placed with location information, and the `#service-map` element to be placed somewhere else on the page.

### `.location`

```HTML
<div class="location" 
     data-name="{{ location.name }}" 
     data-address="{{ location.address }}"
     data-latitude="{{ location.latitude }}"
     data-longitude="{{ location.longitude }}">
```

### `#service-map`

The service map will find every `.location` on the page and add as a marker to the map object.

```HTML
<div id="service-map" class="location-map"></div>
```

This executes on page load.