# Problems to solve

## First functional goal : detection
In one sentence :
> The user wants to be able to identify uniquely each bottle inside his cellar.


## Second functional goal : OCR
In one sentence :
> The user wants to retrieve automatically the bottle informations (name, millesime, ...)

# Inputs

Bottle images:
- one to a few (video feed) per bottle
- acquired locally
- with a quite constant radiometry (normalized acquisition setup) 
- with a quite constant gemometry (normalized acquisition setup) 

# Process constraints

The process needs to fulfill:
- The classes are dynamics. We add classes with new bottles, we remove classes when bottle leave the cellar.
- The learning should be fast ?