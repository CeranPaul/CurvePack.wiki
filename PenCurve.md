Curves are much more useful when combined to make up a perimeter. Such a class needs to have a standard way of dealing with each component curve. PenCurve is a protocol that makes this happen.

Member variable 'usage' is a string that holds information about the intent of any curve. This can be used by the plotting routine to change pen color, width, or pattern. Doing that with a enum would force recompilation for each different application.
