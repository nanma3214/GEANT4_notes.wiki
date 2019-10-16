Macro commands are useful in controlling particle source, visualization, physics and more. There used to be a website documenting all macro commands, but not is not accessible.
http://geant4.web.cern.ch/G4UsersDocuments/UsersGuides/ForApplicationDeveloper/html/Control/UIcommands/_.html

However, the details of those commands can be still found in Qt4 during visualization. When launching the visualization, click on the help button on the left banner, and all available macro commands are in the list.

Here I want to put down some notes on using the /gps command to set up particle sources. Gps refers to general particle source, which is one way  Of course most useful information could be found at 
http://geant4-userdoc.web.cern.ch/geant4-userdoc/UsersGuides/ForApplicationDeveloper/html/GettingStarted/generalParticleSource.html?highlight=gps. 

Also note that this website 
http://hurel.hanyang.ac.kr/Geant4/Geant4_GPS/reat.space.qinetiq.com/gps/examples/examples.html has a lot of very handy demos of the `/gps` command.

There are two quantities that I was constantly confused about when setting up particle sources. First quantity is the intensity parameter in `/gps/source/intensity (intensity)` and `/gps/source/add (intensity)`. This parameter is associated with the source intensities when having multiple source, and does not depend on the area of the source.

The second quantity is the weight when using user defined histogram with the command `/gps/hist/point (Ehi) (Weight)`. This is not a problem if using pointwise spectrum or binwise spectrum but equally spread out. However, when using unequal bins, the weight of each bin actually refers to the density of the bin.

It is always nice to just check those parameters with a simple geometry and verify the output with a sensitive detector.

Lastly, here are some tips on debugging one or more planar particle sources. If having multiple sources, it is nice to check each of them separately. As for each source, there are usually three parameters associated with it: position, angular distribution and energy spectrum. The latter two could be checked by setting up a sensitive detector at the source position and collect its angular and energy information. As for the position of the source, turning on visualization is good enough for a quick check. Sometimes the source particles tend to bounce a lot and it might be difficult to see its position, then I switch the source particles to low energy (~0.1 MeV) electrons which would end up becoming points instead of tracks. This allows me to see the spread out of the source better.

