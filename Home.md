Welcome to the SketchUp wiki!
# Overview

## Environment

SketchUp is not a standalone application. It is intended to be called from within CAMRA_UP, the Windows UI for the CAMRA application with an AS400 DB2 back end. CAMRA_UP uses a command file to call the ClickOnce app-ref file through the desktop shortcut.

SketchUp was initially written as in in-house program for BRMA, and evolved and grew as different features were added. This has resulted in a program that has many classes of over 5000 lines of code, with procedures that have hundreds of lines. This makes maintenance and trouble-shooting very complex and time-consuming. 

Adding to this complexity, there are sections of code and whole classes that no longer do anything, or never did. This is an artifact of the development process, that attempted several paths to implement features. As the successful path was put into place, the old ones were not removed. This can result in variables and classes that are assigned using complex formulas or many dozens of lines of code, which then do nothing.

The first attempts to make SketchUp ready for commercial distribution focused on getting the in-house application tested and deployed via ClickOnce. During UAT within BRMA, bugs were discovered and most remediated with a deal of work.

One bug has persisted. This occurs when a user selects a jump point, the anchor for a new section, and then moves from there to the beginning point of the section in a direction counter to the direction the line has assigned, in which the line was originally drawn. When this happens, the program either crashes or redraws the sketch with errors in the new lines and corners. The entire sketch can be corrupted, and removing the added section does not restore the original sketch.

After several days trying to located the exact point at which the program begins to store and render bad line data, I decided to approach the problem from a greenfield angle. I created a SketchManager project designed to do just the sketching parts now handled by ExpandoSketch. This does not handle the loading of the RAT1 or DESC tables or the calculations of square footage and property value. It is designed only to render and manipulate the sketch, while maintaining the data structures needed to apply the SketchUp results to the DB2 database.

## High-Level Program Flow
The new SketchManager classes use a repository model to load the sketch's MASTER, SECTION and LINE data into strongly typed objects and collections. The changes to the sketch will be applied to the SketchMgrParcel class and its Sections collection, as well as the lines collection of each section. Only when the resulting sketch has been reviewed and approved is anything sent back to the database. This allows for undo of the whole task as well as of individual lines.

### UI Changes

Currently the selection of a jump point is done by right-clicking and choosing "Jump" from the context menu. The program then calculates the closest corner and jumps to the point ending the line that ends at that corner. If the corner contains a point included in multiple sections, the user is asked which section to use as the attachment, or reference, section. 

In SketchManager, I am trying a different approach. In keeping with the visual nature of the jump point selection, I will highlight the corner closest to the mouse when the mouse is within a predetermined distance of the corner point. Clicking on the circle shown will select the point. If it participates in multiple sections, the user will get to choose.

Once the jump point is selected, a form will pop up with a text box for entering a distance in feet, and a set of direction radio buttons with the "legal" directions enabled and all others disabled. The user will be able to enter the distance and direction from the jump point at which to begin the section sketch. This will allow the program to compute the line split based on the directionality of the anchor line, and create two lines that add up to the distance and direction of the original without worrying about how the point was reached. If the direction was opposite the direction of the anchor line, the split will simply use the inverse, anchoring to the end point of the correct segment.

That's the theory, anyway!