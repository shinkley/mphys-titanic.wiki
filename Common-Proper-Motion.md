**Instruction**
1. Create a new directory on analysis, and copy the 3 files to it.
2. Enter "emacs filestar_HIP16095".
3. Check the stellar parameters are correct (the labels are in French but decipherable). In descending order: RA, Dec, RA proper motion, RA proper motion error, Dec proper motion, Dec proper motion error, distance in parsecs, distance error in parsecs.
4. Ignore the two rows with zeroes in. The number immediately below these is the number of epochs being considered. The rows below this are, in descending order:  epoch dates (yyyy mm dd), RA separation of candidate in corresponding epoch, RA separation error, Dec separation of candidate in corresponding epoch, Dec separation error (all mas).
5. Enter your measured separation values and errors, confirming that the +/- sign is correct (e.g. top left quadrant will be +/+). We always assumed an error of 4.976mas (~half a plate scale). Save and close.
6. Do not change the filename of "journal_hip89925.idl". (This is the original file. If you would like to change the file, make a copy and edit it in the your working directory)
7. Enter "nano mouvement_v3_HIP16095.pro". (Any te@xt editor you would like to use)
8. Change any mentions in the code of the filestar text file to the correct file name. Save and close.
9. Enter "emacs journal_hip89925.idl". 
10. Change any mentions in the code of the text file and mouvement file to the correct file names. Save and close.
11. Enter "bash"
12. Enter "idl"
13. Enter "@journal_hip89925.idl". (A command to call) 
14. Close the plots that appear, and repeat the command (this fixes some strange display issues in the images). The astrometry plots will be generated and saved to the directory. 

Codes and data can be found on analysis in this path: `/data/shinkley/Keck_Data/completed_stars/DangerZone/astrometry`

