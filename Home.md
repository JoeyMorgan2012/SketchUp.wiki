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

As the user adds a section to the parcel and lines to the section, the changes will be made to the SMParcel object, not in the database. A global static class SketchUpGlobals now holds all of the common values such as Record, Card, Locality, etc, as well as the Camra Connection and the parcel and SMParcel objects. There is a List<SMParcel> SketchSnapshots in this global file. When the program loads the parcel data, it also creates an SMParcel and assigns it a SnapshotIndex of 0; It then creates a working copy and gives it an index of 1, and adds both to the list. 

ParcelWorkingCopy is a property of SKetchUpGlobals that always returns the last SMParcel in the snapshots list. As each change point is reached, a new copy is added to the list. Rolling back the change is as simple as deleting the last copy, which will then return the previous version. In release 2 I expect to refine this with change descriptions and the option to roll back several changes at once,




### UI Changes

Currently the selection of a jump point is done by right-clicking and choosing "Jump" from the context menu. The program then calculates the closest corner and jumps to the point ending the line that ends at that corner. If the corner contains a point included in multiple sections, the user is asked which section to use as the attachment, or reference, section. 

At this point in the process, the user can click `Begin` to start drawing, or move along the line of the reference section where the jump point is located and click `Begin` and the text of the button changes to "Active." If no new addition type has been selected, the user gets a warning that they must select a new addition type. I feel that this is not smooth. Instead, I am going to disable the `"Begin"`button until an addition type is selected. That way the user has a visual indication that a step is missing. I would also like to disable the jump point selection until a type is selected, to force the order of the workflow into logical order. 


Currently, the `Close Section` button is also enabled during all of the drawing process, and will attempt to create the final line to close a section where there is only one line needed to close the section. This can cause problems if the next-to-last line is not the same length as its opposite, and the final line causes an error if UnDo is selected. 

Instead, we are moving the Auto-Close feature to a future release, and the user will have to close the section manually. As this is only a couple of keystrokes, and much easier than the AS400 entry method, I do not anticipate friction. 

In addition to removing AutoClose, the Close Section button is renamed to End Drawing and is disabled if the section doesn't close.