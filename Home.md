# Problems to solve
## First functional goal : detection
In one sentence :
> The user wants to be able to identify uniquely each bottle inside his cellar.

## Second functional goal : OCR
In one sentence :
> The user wants to retrieve automatically the bottle informations (name, millesime, ...)


# Inputs
## Bottle images
- one to a few (video feed) per bottle
- acquired locally
- with a quite constant radiometry (normalized acquisition setup) 
- with a quite constant gemometry (normalized acquisition setup) 
## Heuristics
- Each scanned bottle is unique

# Classification
## Constraints
The process needs to fulfill:
- The classes are dynamics. We add classes with new bottles, we remove classes when bottle leave the cellar.
- The learning rate must be **very fast** since there is not a lot of input data.
- The learning time should be quite fast? Not mandatory. If we add and remove bottles in row, learning can be batched a bit.
- The classes are conservatives. If we add a classe (i.e. a bottle), the learning **must not** modify previous validated classes

# Wine label preprocess
## Goal
Extract and unwrap the wine label

## Label extraction
- Threshold
- FindCountours

## Unwrap
- Line detector
- Selection of the more vertical/longuest to get bottle sides
- Unwrap with cylinder bottle hypothesis (like http://stackoverflow.com/questions/12017790/warp-image-to-appear-in-cylindrical-projection)