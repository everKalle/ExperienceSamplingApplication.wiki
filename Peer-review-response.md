Meie vastused vigadele/probleemidele on märgitud:
> nii

***

# Code review
## Android
inefficient code/unneeded code - Master brach has a lot of logging in it.
> Absolutely fair, logging does not belong in the master branch and will be removed by the 4th iteration
        
dead Code - some files have huge chunks of code that is commented out Ex. MainActivity.java
> Again a valid point, will be fixed by the 4th iteration
           
design issue - empty file SyncStudyDataTask.java
> Was a class yet to be implemented. But the point is fair, the file should have not existed in the reviewed commit as it served no purpose. _//TODO: Android team please confirm, this might not be totally accurate_

# Installation test
## Android
[...] build failed to build the project. I asked the team, got a small fix where i had to add       
`android { lintOptions { abortOnError false } }` [...]
> _//TODO: Android team, please comment on this, I don't have enough knowledge about said subject._

## BackEND
Guide did not open XAMPP download page when clicking on XAMPP, instead opend the same page i was on.
> Valid point, somehow forgot to add the proper link. Fixed.

Apache did not start. Fixed it by closeing Skype.
> While this is not a direct problem with our application, I guess it might be useful to point said conflict out in the build guide.

Got it to run but had 3 php errors on screen. Not fatal errors so got to use the webapp
> The php errors are a valid concern, though it would be useful if you had provided us with the error descriptions and/or screenshots of said errors, as currently I have no idea what they were or what caused them.

# Acceptance test
## Android

Alarm volume tab has no exit button, is my setting saved when I click off the popup or no?(it did save)
> Valid point. A confirm/OK button should be added to the popup. _//TODO: Android team, modify this when said issue is fixed._
