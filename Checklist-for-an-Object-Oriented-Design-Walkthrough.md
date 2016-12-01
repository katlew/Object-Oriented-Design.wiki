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

1. Is the class' invariant documented?

1. Is the class' invariant so complex that it suggests another set of core representational variables would be a better basis for the internal class design?

1. Does each of the class' operations have a documented pre-condition and post-condition?

1. If the class inherits from a superclass, does its type conform to the type of its superclass? That is, is its invariant at least as strong as its superclass'? For each of its operations, does the operation have the same formal signature as the corresponding operation in the superclass and does the operation obey the principles of contravariance and covariance? If the answer to any of these questions is "No", then why not? Is that reason documented?

1. If the class inherits from a superclass, is the principle of closed behavior followed? That is, do all operations of the superclass respect the class invariant of the subclass? If not, then what countermeasures has the designer of the subclass taken?

1. Does the class inherit any features of a superclass that should be private to the superclass? (In some languages, all features of a superclass are visible to a subclass.) If so, why? If so, what configuration-management practices will ensure that a change to the superclass' internal design will be reflected in the subclass?

1. (This question is especially germane if the above question yielded a "Yes.") Does the subclass really capture a more specialized version of the concept that the superclass captures? In other words, does the subclass pass the _**is a**_ test? If not, why not?

1. (This question is especially germane if the above question yielded a "No" or if the subclass cancels several inherited operations through overriding.) Is inheritance appropriate? Or would message forwarding (from the subclass to the superclass) yield a sounder class-reuse structure?

1. Is any part of the class hierarchy (superclass/subclass inheritance structure) too deep? ("Too deep" is obviously subjective, but five or more levels beneath a root class should trigger a warning.) If so, should message forwarding, rather than inheritance, be used anywhere in the hierarchy?

1. Do subclasses of a common superclass contain similar or identical features that should be moved to the superclass?

1. If the design exploits multiple inheritance, do the inherited class invariants conflict in any way in the inheriting subclass? Do any inherited names clash? Is the principle of closed behavior respected by all superclasses, or handled by the subclass? Is type conformance between superclasses and subclass obeyed (with the possible exception of abstract superclasses, such as mix-in classes)?

1. If message forwarding is used, is it appropriate? Or would inheritance yield a more efficient or maintainable class re-use structure?

1. Does any operation used by the class (or defined on the class) have a ragged SOP? If so, should other classes be extended to include that operation or should the operation be defined and implemented higher int he class hierarchy in order to give the operation a complete COP?

1. For each operation exploiting polymorphism, does the SOP of the variable (pointing to the target object) lie within the SOP of the operation?