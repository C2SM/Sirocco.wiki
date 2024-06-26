# Graph workflow

Some ideas/questions/remarks about the sequence of operations that the `WorkGraph`-like object should do. These can have a structural influence, e.g. on subclassing `WorkGraph` vs nesting it into a higher level class.

## Job submission

- Before submitting a job corresponding to a `WCTask`, the config files (think namelist) must be generate taking by updating the user-provided namelist (considered as a tempelate) with the following info:
    - the current cycling point (date)
    - the relative path of the output data

- At submission time, the absolute path of a `WCTask` working directory  is generated. It should be used to update the `abs_path` property of the output `WCData` objects.
