## General Tips
* Please start by making sure you have read the [README.md](https://github.com/Dash-Industry-Forum/dash.js/blob/development/README.md)
* Follow the code standards set by the .jscsrc config.  
* Just run the grunt debug for quick builds during development. 
* Make sure you run grunt before you commit so that you may catch test failures,  lint issues,  or syntax errors. 

## Project Structure
* You will notice a certain folder structure inside or src/
 * /streaming: agnostic code to the MPEG-DASH specification. You will not find any terms like Period or AdaptationSet in this code. This was done so other streaming technologies like MicroSoft Smooth Streaming or HLS could be implemented by extending on the code from /streaming. You will find general scheduling logic, ABR rules and system logic in this folder. 
 * /dash: Code specific to the DASH specification. You will find all the DASH centric logic in this layer including  segment template, index and timeline logic. You will find DASH manifest parser at this layer as well.
 * /mss: Code specific to MicroSoft Smooth Streaming.  

## FactoryMaker
* This class is a critical factory responsible for the creation of all the objects initialized by calling player.create()
* At the bottom of every file in the project you will see some FactoryMarker logic. Please get familiar with this code. If you add a singleton or a class you will need to follow this method. 


## MediaPlayer
* MediaPlayer is the main API layer and acts like a facade to the streaming library.
*  

 