## Background
With any sufficiently complex system there are going to be long standing issues, missing features, bugs and quirks.
In general things that deviate from expectations. Theses may be from the past, may be fixed in the future or may not be fixed.

This pages is an attempt to document many of them. 

# Issues
 
## Subclass of Helper needs to set `mUseViewMeasure = true` to "wrap children" 

This was not needed before 2.0.2 but adds unnecessary cost for helpers that do not need it.

