## Observed bugs and/or odd behaviour

* If user clicks on "Delete areas" and then clicks on "Create new area", the user can successfully create an area, but if he/she clicks on it, it is deleted, as if the the "Delete" mode is still active. This might just be a problem with the example page or maybe this behaviour is intended, but then the page should show an indication to which mode is currently active, so that there would be less confusion.

* If user imports GeoJSON data and then clicks on "Delete areas" and then clicks on "Select areas", it still deletes areas instead of selecting them, when clicking on areas.

* If user imports GeoJSON data and then clicks on "Select areas", selects some area and then clicks "Delete areas", it only manages to delete the selected area, not others (It seems you have to click "Delete areas" twice to delete other areas).

All of these behaviours were observed on the example page, provided by the authors and also on our own test page (which was in fact very similar to the provided example page).

## Code review
//todo