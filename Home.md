## How to build and run the application
Mon12 can be built and run from an IDE or from command line.

### Building and running the project in Netbeans
- From the ''File'' menu, select ''Open project...'' and select the clas12mon directory.
- Right-click on the project and select ''Properties'' from the drop-down menu. Go to the ''Run'' option and add the following string in the VM field -DCLAS12DIR=path-to-your-coatjava-installation. See the the following picture as an example.
![](https://github.com/JeffersonLab/clas12mon/blob/master/images/Screen%20Shot%202021-06-03%20at%2017.47.08.png)
- Click on the ''Build'' or ''Clean&Build'' button to compile the project.
- Click on the ''Run'' button to start the GUI.

### Building and running the project from command line
- cd to the clas12mon directory and execute the following commands to build the project:

  `mvn clean`

  `mvn install`

- Set the environment variable ''CLAS12DIR'' to point to your coatjava installation.
- Run the executable script

  `./bin/mon12`
 
### Command line options
- Run the following command to visualize the available options

  `./bin/mon12 -h`
- The output will look like as follows:
```java
+-------------------------------------------------------------------------
| Starting CLAS12 monitoring app
+-------------------------------------------------------------------------
INSTALLATION DIRECTORY =  ./bin/..



*******************************************
*      PROGRAM USAGE : by OptionParser    *
*******************************************



     Usage : mon12 

   Options :
 -geometry : Select window size, e.g. 1600x1200 (default = 1600x1000)
  -logbook : Select electronic logbook (default = HBLOG)
     -tabs : Select active tabs, e.g. BST:FTOF (default = All)
```
- Use the ''-geometry' option to select the size of the GUI window.
- Use the option ''-tabs'' to select the subsystem tabs to be displayed. For example, the command below will activate only the CND and CTOF tabs and the corresponding summary tab, i.e. the CD tab. All other tabs will not be displayed. In this configuration, when uploading the histograms to the logbook or saving the plots to file, only the displayed tabs will be saved. If no ''-tabs'' option is specified, all the available tabs will be displayed.

  `./bin/mon12 -tabs "CND:CTOF"`

- Use the option ''-logbook'' to select the logbook where to save histogram pictures. The default is ''HBLOG''.

<!--
## Using sub-tabs
Each detector monitor has 1 sub-tab by default.
To add additional sub-tabs, see DCmonitor.java as an example.
In particular, notice that the sub-tabs are added in the constructor:
```java
    public DCmonitor(String name) {
        super(name);
        
        this.getDetectorCanvas().addCanvas("canvas2");
        this.init();
    }
```
And properties are set in the createHistos() method:
```java
    @Override
    public void createHistos() {
        // initialize canvas and create histograms
        this.setNumberOfEvents(0);
        this.getDetectorCanvas().getCanvas("canvas1").divide(2, 3);
        this.getDetectorCanvas().getCanvas("canvas1").setGridX(false);
        this.getDetectorCanvas().getCanvas("canvas1").setGridY(false);
        this.getDetectorCanvas().getCanvas("canvas2").divide(2, 3);
        this.getDetectorCanvas().getCanvas("canvas2").setGridX(false);
        this.getDetectorCanvas().getCanvas("canvas2").setGridY(false);
        ...
        ...
        for(int sector=1; sector <=6; sector++) {
            this.getDetectorCanvas().getCanvas("canvas1").cd(sector-1);
            this.getDetectorCanvas().getCanvas("canvas1").draw(this.getDataGroup().getItem(sector,0,0).getH2F("occ"));
            this.getDetectorCanvas().getCanvas("canvas2").cd(sector-1);
            this.getDetectorCanvas().getCanvas("canvas2").draw(this.getDataGroup().getItem(sector,0,0).getH2F("raw"));
        }
        this.getDetectorCanvas().getCanvas("canvas1").update();
        this.getDetectorCanvas().getCanvas("canvas2").update();
```
and an @Override setCanvasUpdate(int time) method as been added:
```java
    @Override
    public void setCanvasUpdate(int time) {
        this.getDetectorCanvas().getCanvas("canvas1").initTimer(time);
        this.getDetectorCanvas().getCanvas("canvas2").initTimer(time);
    }
```
-->