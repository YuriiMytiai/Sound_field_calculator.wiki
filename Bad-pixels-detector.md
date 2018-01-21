Jar with simple application for checking camera's sensor for bad pixels added to Project_2 folder.
To use this app:

1) take photo with closed camera lens (photo must be black) with maximum fnumber (maximum closed aperture), long exposure time (at least 0.5 sec) and ISO equal or bigger than 1600;
2) save your photo in JPG format;
3) run application, select photo you made, set thresholds for HOT RGB values from 0 to 255 (this threshold is a difference between RGB values, for example if (R-G > rThreshold) & (R-B > rThreshold) it means that this pixel is Hot in R color (it lights red on image)), recomended values 5-30. Set threshold for DEAD pixels (pixel is dead if (R > deadThreshold) & (G > deadThreshold) & (B > deadThreshold)).

Percantage is numberOfHotPixels / (pictureLength * pictureWidth).

Bad pixels are HOT ot DEAD.