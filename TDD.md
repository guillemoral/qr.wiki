# The Three laws of TDD

The essence of TDD entails the discipline to do the following:

1. Create a test suite that enables refactoring and is trusted to the extent the passage implies deployability. That is, if the test suit passes, the system can be deployable.

2. Create production code that is decoupled enough to be testable and refactorable.

3. Create a extremely short-cycle feedback loop that maintains the task of writing programs with a stable rhythm and productivity.

4. Create tests and production code that are sufficiently decoupled from each other so as to allow convenient maintenance of both, without the   impediment of replicating changes between the two.

# The First Law

_Write no production code until you have first written a test that fails due to the lack of that production code._

# The Second Law

_Write no more of a test that is sufficient to fail or fail to compile. Resolve the failure by writing some production code._

# The Third Law

_Write no more production code that will resolve the currently failing test. Once the test passes, write more test code._

# The Fourth Law

_First make it work. then make it right._
_The law of refactoring. First you write a small amount of failing test code. Then you write a small amount of passing production code. Then you clean up the mess you just made._

![RED_GREEN_REFACTOR](https://user-images.githubusercontent.com/805764/235366832-3369ca6d-ea2e-4976-8c4c-7a2c8419682d.svg)


