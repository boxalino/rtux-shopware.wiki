In order to have meaningful real-time recommendations and relevant statistics for the reports, the API tracker **must** be enabled.

The API narrative tracker is able to follow user-activity, to closely track what content the user is currently viewing and/or what has left an "impression" on the visitor.

## Template requirements
In order to receive the relevant tracking information, the proper [markups **must** be used in the templates](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/8716641/JS+Tracker+API#Narrative-HTML-markup-requirements).

If your integration relies on the default theme files, please apply the markups.

## Integration

**the tracker logic is provided in the framework layer**

The following events are available: [page view, category view, product view, search event, add to basket, login and order](https://github.com/boxalino/rtux-shopware/tree/master/src/Resources/app/storefront/src/rtux-api-tracker/events). These are enabled by default and are part of the [widget (ex:rtuxApiTracker)](https://github.com/boxalino/rtux-shopware/blob/master/src/Resources/app/storefront/src/rtux-api-tracker/rtux-api-tracker.plugin.js).


When the tracker is enabled, compile the theme (if needed)/clear cache.

## Technical references
For more information or extended use-cases, please consult the [JS Tracker API documentation](https://boxalino.atlassian.net/wiki/spaces/BPKB/pages/8716641/JS+Tracker+API)