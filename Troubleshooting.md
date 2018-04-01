Welcome to the timezone-boundary-builder troubleshooting wiki!  This page will contain common problems encountered with the script and recommendations on how to overcome them.

## `Error: No data found for this query:`

This error happens when no geographic data was found with a overpass query.  This can happen because of 2 reasons:

1.  A feature may have been deleted from OpenStreetMap.  Usually, this is due to user error and the feature should be restored in OpenStreetMap.
1.  The metadata for the feature in OpenStreetMap has changed so that the original query no longer works.  Most often, some attributes of the feature will have been deleted or changed and the data should simply be corrected or added back.