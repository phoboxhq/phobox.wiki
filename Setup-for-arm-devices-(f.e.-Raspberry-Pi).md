Phobox is deployed as a simple jar file with all requirements in it. Just the Java Runtime Environment 8 (JRE) or higher is needed. The current JRE for arm devices (like the raspberry pi) does not contain the JavaFX files. In the following all steps are explained to run Phobox on arm devices especially the Raspberry pi.

### Install java
1. Download [JRE 8+ for Linux ARM 32 Hard Float](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) an put the file to the Pi
2. Extract the tar.gz file
3. Install java described like [here](http://www.rpiblog.com/2014/03/installing-oracle-jdk-8-on-raspberry-pi.html)

### Install JavaFX files
1. Download [JavaFX Embedded SDK armv6 hard float](http://gluonhq.com/products/mobile/javafxports/get/)
2. Extract the files and copy them to your java directory described like [here](http://docs.gluonhq.com/javafxports/#_embedded)

### Download phobox and run it
1. Download [phobox zip file](https://github.com/Milchreis/phobox/archive/master.zip) and put it on raspberry pi
2. Extract zip file
3. Run with: java -jar phobox/bin/phobox.VERSION.jar -nw