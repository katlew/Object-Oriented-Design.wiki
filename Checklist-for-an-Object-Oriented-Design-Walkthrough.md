### Questions

1. Should the class under review (and others like it be built), or should it be purchased from an outside vendor? (This question is especially germane for foundation classes and many architectural classes.)

1. Does a new class really need to be built, or could an existing class in the library be modified, extended, or generalized?

1. Does the class make as much use as possible of existing classes in the library?

1. Is any connascence (including contranascence) present that's not readily apparent from the code? Where is that connascence documented?

1. Is the class too large or complicated to assess the connascence that exists within it?

1. Does any connascence violate the encapsulation boundaries of object orientation?

1. Does the class rely on any assumptions in order to work correctly? Do any other classes also rely on the same assumptions? How likely are those assumptions to change? Where are the assumptions documented?

1. Does the class have a degree of reusability that's appropriate to its domain?

1. Is the encumbrance of the class appropriate for its domain?

1. Is the class' context of applicability--the types of systems or situations in which it's intended to be usable--documented? Should that context be broadened by generalizing the class, or reduced by making the class more restrictive?

1. Does the class have mixed-instance, mixed-domain, or mixed-role cohesion? If so, why?

1. Is any part of the class' design dependent on a coding language or operation environment? If so, can that part be factored out? If not, is the dependence documented?