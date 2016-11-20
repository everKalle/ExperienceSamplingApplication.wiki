
***

### Reviewed commit [a740821](https://bitbucket.org/MMartiM/maps-js-lib/commits/a74082172bad905afa1eccd855b6cd52dcbe7d89)

***

## Code review
There was one flaw found in the code:
* Line 164 in maps.js: `colToggable = colToggable || true` will always set the value of _colToggable_ to **_true_** even if the function `maps.buildLegend` is called with this argument being **_false_**.          
If I understand correctly your intention is to set the value of _colToggable_ to **_true_** if the function `maps.buildLegend` is called with no arguments. In that case, more suitable code would be:        
`if( typeof colToggable == 'undefined' ) {
    colToggable = true
}`  

***

## Installation test
There was one problem I ran into while following the installation guide. On step 3 the guide says to include the function name `initalize` as the callback with the example being:           
* `<script async defer src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY_GOES_HERE&libraries=geometry&callback=initialize"></script>`          

This exact code did not work and instead I had to use:             

* `<script async defer src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY_GOES_HERE&libraries=geometry&callback=maps.initialize"></script>`             
           
Otherwise the installation guide is easy to follow and sufficiently detailed.               

***

## Observed bugs and/or odd behaviour

* If user clicks on "Delete areas" and then clicks on "Create new area", the user can successfully create an area, but if he/she clicks on it, it is deleted, as if the the "Delete" mode is still active. This might just be a problem with the example page or maybe this behaviour is intended, but then the page should show an indication to which mode is currently active, so that there would be less confusion.

* If user imports GeoJSON data or creates a new area and then clicks on "Delete areas" and then clicks on "Select areas", it still deletes areas instead of selecting them, when clicking on areas.

* If user imports GeoJSON data and then clicks on "Select areas", selects some area and then clicks "Delete areas", it only manages to delete the selected area, not others (It seems you have to click "Delete areas" twice to delete other areas).

All of these behaviours were observed on the example page, provided by the authors and also on our own test page (which was in fact very similar to the provided example page).