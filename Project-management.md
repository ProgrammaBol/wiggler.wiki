# Project Management Slither

## Project overview

There are several parts constituting a Slither project other than the users' code. We need a viable method to package them all without exposing too much details of the underlying structure.

The project should be a directory with a project.metadata containing a dictionary describing the global characteristics of the project itself. At the moment I would write
in it:

 - project version
 - project name
 - creation date
 - author name or email 
 - Self Sufficiency level

It would be possible to gather such informations via a simple wizard and record them into the metadata file using a simple json on yml format.

## Project directory structure

There are two different structures flavors possible, a flat one or a deeply nested one.
The flat one, despite of his nickname, should be something like the following sample

- root
 -- .project.metadata 
 --  main.py
 + sound
 + image
 + font
 + src
 + build (?)
 
Where the directory names are explicative of their content. The files are filed by their gender and the sources relative to the different sprites are maintained into a common directory indentified just by their filename.

The nested architecture should have several subdirs, one for every sprite in the project and one for the stage, containing the images, sounds an fonts needed for the different sprites.

- root
 -- .project.metadata 
 --  main.py
 + stage
    + sound
    + image
    + font
 + sprite_0
    + sound
    + image
    + font
 ...
 + sprite_n
    + sound
    + image
    + font
 + Build (?)

The build dirs should be used, ideally, to contains the artifacts created by slither to produce the actual code.

### shallow vs nested 

The main advantage of the first schema is that the entire structure can be deployed at once on project creation, the drawbacks are the clash of resource names and the difficult attribution of resources to a single sprite. We can mitigate the last one by filing a sprite metadata file for every file or by nesting this data into the sprite (polluting the code, though)

The advantage of the nested policy is that every single sprite contains its resources for a easiest management. The directory struture, though have to be managed for the entire lifetime of the project.
