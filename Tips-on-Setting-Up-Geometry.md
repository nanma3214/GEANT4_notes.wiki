The application developer guide already gives very specific notes on how to set up geometries. In essence there are three things necessary: solid, logical volume, and physical volume. Solid defines the shape and the size of the geometry, logical volume assigns the material, and the physical volume defines its position. One logical volume could have multiple physics volumes associated with it.

Here are a couple of tips in setting up the geometry.

## Mother/daughter volumes
Mother/daughter volumes could come really handy when having nested volumes (e.g. gas chamber). The daughter volumes only need coordinated defined relative to their mother volumes. However, not quite sure what would happen if the mother volume is rotated.

## Way to cheat in calculating the coordinates
The position of a volume is defined by a G4ThreeVector, such as `G4ThreeVector(1*cm, 1*cm,  1*cm)`. Each of the argument in G4ThreeVector can be as long as possible, which means it could be something like 6*inch+2*foot -15*inch (I have defined inch and foot in my code previously). However adding two G4ThreeVector might not be possible.

If wish to convert the coordinates from 6*inch+2*foot -15*inch to cm, one way is to set variables named inch and foot in R as

	inch <- 2.54
	foot <- 2.54*12
and then run the line `6*inch+2*foot -15*inch` to get this distance in cm.


## Geometry debugging
### Subtracting solid: color the solid that is being subtracted as a test
Qt4 might not be very handy when drawing geometries with boolean operation. It is sometimes possible to place another geometry at the place where subtraction happened to make sure that the subtraction was assigned at the correct coordinate. For instance, the geometry below is a combination of two rectangular shells, while the red part was subtracted to make it through between shells. But Qt4 could not reflect the through part in wireframe mode. With the third red box placed at the position, and if no overlap warning, ensures that the subtraction is successful.

![](https://github.com/nanma3214/GEANT4_notes/blob/master/overlapping.png?raw=false)

### Click on the volume in Qt4 to check material
Sometimes volumes could be assigned with incorrect materials, which would pass all syntax checks. Qt4 comes with the feature to pick which allows users to click on volumes and particle tracks and returns more details, including material of the volume. To do this, just click on the pick icon on the top left banner during visualization.
![](https://github.com/nanma3214/GEANT4_notes/blob/master/qt_toolbar.png?raw=false)