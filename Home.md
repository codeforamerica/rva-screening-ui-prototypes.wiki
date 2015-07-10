Welcome to the rva-screening-ui-prototypes wiki!

## File Structure

So here's a starter set of files:

```SCSS
@import "variables.scss"; // colors, break points (can be as large or small as we like)
@import "mixins.scss";

// base
@import "base/globals.scss"; // fonts, tag styles, anchor styles, lists, etc.
@import "base/layout.scss"; // scaffolding, column breaks, @media, etc.
@import "base/buttons.scss"; // all of the buttons
@import "base/alerts.scss"; // OR "base/notifications.scss "base/validations.scss"
@import "base/icons.scss"; // iconology (potentially doesn't need to be unique file)

// nav
@import "nav/header.scss";
@import "nav/tabs.scss";
@import "nav/breadcrumbs.scss";
@import "nav/footer.scss";

// forms
@import "forms/structure.scss"; // form layout, edit buttons, tabulated forms, many-to-ones, validation UI
@import "forms/fields.scss"; // field styles
@import "forms/actions.scss"; // I think this should be part of base/buttons.scss instead of in /forms
@import "forms/filter.scss"; // all styles for anything involved in filtering (could be in /nav)

// patient
@import "patient/listings.scss"; // any lists of patients
@import "patient/search.scss"; // searching for patients (uses forms/fields.scss?)

// misc (unsure of where to include these)
@import "misc/maps.scss";
```

In order to give us a good starting point, let's assume we are working 100% mobile with a single column. This will allow us to focus on style, rather than scaffolding and alignment. 

**BEGIN CSS FRAMEWORK RANT**: One thing I'd really like to avoid is relying on combinations of 3 classes or more for styling elements. What really gets me frustrated with using bootstrap is that you can have this ridiculous string of classes `col-sm-6 pull-left success sm-hide mobile-free clearfix etc`, which makes you completely lose sight of what's important and what's a hack. It can also start feeling like you're writing inline styles this way, which is the opposite of CSS. Bootstrap tries to work for anything, whereas we are just writing styles for one thing. **END CSS FRAMEWORK RANT**

Huzzah!



