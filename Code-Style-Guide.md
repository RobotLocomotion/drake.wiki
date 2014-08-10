This section defines a style guide which should be followed by all code that is written
in Drake. Being consistent with this style will make the code easier to read, debug,
and maintain. The section was inspired by the [C++ style guide for ROS](http://www.ros.org/wiki/CppStyleGuide). 
It makes use of the follow shortcuts for
naming schemes:
- CamelCased: The name starts with a capital letter, and has a capital letter for
each new word, with no underscores.
- camelCased: Like CamelCase, but with a lower-case first letter
- under_scored: The name uses only lower-case letters, with words separated
by underscores.
- Under_scored: The name starts with a capital letter, then uses under_score.
- ALL_CAPITALS: All capital letters, with words separated by underscores.

Note: Many of the files in the repository were written before this style guide, or did not follow it precisely.  If you find style errors, go ahead and change it and submit a pull request.  
- In General:
  * Robot Names are CamelCased.
- In Java:
  * Class names (and therefore class filenames/directories) are CamelCased
  * Methods names are camelCased
  * Variable names are under_scored
  * Member variables are under_scored with a leading m_ added
  * Global variables are under_scored with a leading g_ added
  * Constants are ALL_CAPITALS
  * Every class and method should have a brief _javadoc_ associated with it.
  * All java classes should be in packages relative to the drake root,
   e.g.: package drake.examples.Pendulum
- In MATLAB:
  * All of the above rules hold, except:
  * Member variables need not start with m_ since the requirement that they are referenced with obj.var makes the distinction from local variables clear
  * Variable names that describe a matrix (instead of vector/scalar) are Under_scored.
  * Calls to MATLAB class member functions use `obj = memberFunc(obj,...)`.
  * All methods that are outside runtime execution loops begin by checking their inputs (e.g. with `typecheck.m`).
- In C++:
  * All of the above rules still hold.
  * Filenames for .cpp and .h files which define a single class are CamelCased.
  * Filenames for .cpp and .h files which define a single method are camelCased.
  * Filenames for any other .cpp and .h files are under_scored.
  * Header files should only include other header files if they are absolutely necessary for that header.
  * No template instantiations in header files.
- In LCM:
  * LCM types are under_scored with a leading lcmt_ added. If the type is specific to a particular robot, then it begins with lcmt_robotname_.
  * Channel names are under_scored, and ALWAYS begin with `robotname_`. Although robotnames are CamelCased, their use in LCM channels and types should be all lowercase
  * Variable names in LCM types follow the rules above.


### Version number

We'll adopt the following convention for version numbers in Drake:  The version number will have the format W.X.Y.Z where
- W = major release number
- X = minor release number
- Y = development stage*
- Z = build

* Development stage is one of four values:
- 0 = alpha (buggy, not for use)
- 1 = beta (mostly bug-free, needs more testing)
- 2 = release candidate (rc) (stable)
- 3 = release
Z (build) is optional. This is probably not needed but could just refer to the revision of
the repo at the time of snapshot. Numbered versions should be referenced via tags.