We use MAJOR.MINOR.PATCH semantic versioning in two different flavours. One for versioning code, and the other for releases.

  - Versioning Code
    - Where possible, all code must have labels indicating the iteration of the file. 
    - In JS, this is done in JSDoc style docblocks.
    - Code versions follow the format `vM.m.p`
      - `M` = Major: Incremented for any radical changes, such as total rewrites.
      - `m` = Minor: Incremented for small changes, such as a few new/modified function(s) in a class.
      - `p` = Patch: Incremented for smaller changes, e.g. bug fixes, typo corrections. Patches should not change *intended* functionality.
  
  - Versioning Releases
    - When the `master` branch contains a robust build, a release will be made.
    - Release numbers follow the format `rY.M.m`
      - `Y` = Year: A 2-digit integer indicating what year the release was made, where `00` is the year 2000.
      - `M` = Major: Incremented for big changes, like new features, rewrites, etc.
      - `m` = Minor: Incremented for bug fixes or introduction of smaller features.