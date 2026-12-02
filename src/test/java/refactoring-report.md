Assignment 6: Refactoring and Metrics

Name: Christina Thompson (cthomp79)

Part 1: Focused Refactoring

1.1 Guided refactoring

In no more than 150 words, identify the problem and its location, explain why it matters, describe what you changed, and state how you confirmed that behavior was preserved.

Commit: bca36b2

Made changes to parameters accepted, still had isbn checked by local variable

main.Checkout.java:318-326

Why it matters:

The API used a Book object for checkout operations and the String ISBN 

for return operations. This inconsistency will make the interface less intuitive

and could produce errors without the checks for the same object vs String

to describe a parameter of an object. Changing the returnBook to accept the

Book object will align it with the type of object for checkoutBook, which creates a more consistent object-oriented API.

I have updated all callers and tests to use the new signature and ran the test suite. All tests pertaining to the 

returnBook method continued to pass while the behavior remained unchanged. 



1.2 Independent refactoring

In no more than 150 words, identify the problem and its location, explain why it matters, describe what you changed, and state how you confirmed that behavior was preserved.

Commit: ccc664d

The class Book.java has the method setAvailableCopies() which was allowing a public setter as a method that allowed external code to modify inventory counts directly. This bypasses the normal checkout and return method's workflows and allowed callers

to make direct changes to the inventory management. In removing the setAvailableCopies() as a setter in this class will protect the changes to this inventory count, and with the addition of workflow changes in the checkout() and returnBook() functions, the changes made to the available copies will still maintain an accurate change of available copies based off the changes made by the inventory system. This will enforce a stronger workflow for those methods, and protect the library's business rules.

After updating the implementation of book availability being managed by the checkout and return operations, the existing automated test suite was updated. After verifying the internal design and access to the state of the inventory management was preserved, successful refactoring was noted.



Part 2: Metrics Before and After Refactoring

| Metric	| Tool or command	| Scope	| Before	| After |
|---------------|-----------------------|-------|---------------|-------|

|Public Methods | Manual Count          | Book  |     12        |  11   |

| PMD Warnings  | ./gradlew pmdMain     | src   |     8         |   7   |

&#x09;			

&#x09;			

In no more than 250 words, explain why you selected these metrics and whether your refactoring had a measurable impact on them.

The number of public methods and PMD warnings were selected because both of these metrics measure maintainability and code encapsulation. Public methods indicate the size of a class's public interface and smaller public interface reduces coupling and makes the class easier to use correctly. The PMD warnings provide an automated measure of potential code-quality issues. 
The refactoring done in the above tasks has a measurable impact on both metrics. The number of public methods of the Book class decreased after removing the setAvailableCopies() method and restricting the inventory updates to the checkout and returnBook workflows. This will also improve the encapsulation and reduce the direct access to internal state that was being provided by the setAvailableCopies() method. 
The PMD warnings decreased from 8 to 7 after the refactoring. This is evidence that there is an overall improvement in code quality.
These metrics are useful because they reflect the goals of refactoring. Better encapsulation was achieved, exposure of the internal state was decreased and there is an improvement in code maintainability. 



Part 3: Design Analysis

In no more than 250 words, explain why the broad responsibilities in `Checkout` may be a problem, describe a maintainability or testing risk, and explain how you might divide the responsibilities in a future redesign. You do not need to implement the redesign.

The Checkout class is responsible for multiple tasks like validating patrons, checking book availability, updating inventory, calculating fines, and recording inventory transactions. Any changes made by the Checkout class can have consequences of modifications to this class requiring modifications of other classes. This makes the code harder to read and maintain with different changes to update the usability of the program. 
Maintainability regresses when the Checkout class is changed or build on to validate new actions from other classes. Testing also becomes more difficult because unit test cases need to cover all the interactions being introduced, creating more complex and time-consuming tests. 
In a future redesign for this inventory system, I would divide the responsibilities of the Checkout class into smaller subclasses. Something that handles Patron's services (like validation of a patron, their fees, their eligibility to checkout books), an inventory service class to handle booklists and availability and many more subclasses will help organize the principles the inventory management system is expected to maintain with the ability to add new features. Having smaller classes that handle specific tasks will also alleviate the implementation of testing scenarios. 





Part 4: Final Verification and Verdict

Test command: `./gradlew clean test`  
Result:


CheckoutBlackBoxSample > T2: Unavailable book returns error code 2.0 > \[1] class Checkout FAILED

&#x20;   org.opentest4j.AssertionFailedError: Expected error code 2.0 for unavailable book for Checkout ==> expected: <2.0> but was: <0.0>

&#x20;       at app//org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)

&#x20;       at app//org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)

&#x20;       at app//org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)

&#x20;       at app//org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:86)

&#x20;       at app//org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1021)

&#x20;       at app//CheckoutBlackBoxSample.testUnavailableBook(CheckoutBlackBoxSample.java:117)



CheckoutBlackBoxSample > testBelowCheckoutLimit() PASSED



CheckoutBlackBoxSample > testFineBelowLimit() PASSED



CheckoutBlackBoxSample > testSuspendedPatron() PASSED



CheckoutBlackBoxSample > testCheckoutLimit() PASSED



CheckoutBlackBoxSample > T1: Successful checkout - available book, eligible patron > \[1] class Checkout PASSED



CheckoutBlackBoxSample > testFineAtLimit() PASSED



CheckoutBlackBoxSample > testSuccessfulCheckout() PASSED



CheckoutBlackBoxSample > testRejectedCheckout() PASSED



CheckoutBlackBoxSample > testFineAboveLimit() PASSED



CheckoutWhiteBoxSample > WB Test: Matches type - all books counted PASSED



CheckoutWhiteBoxSample > WB Test: countBooksByType - null type branch PASSED



CheckoutWhiteBoxSample > WB Test: countBooksByType - empty inventory PASSED



CheckoutWhiteBoxSample > WB Test: five loop iterations PASSED



CheckoutWhiteBoxSample > WB Test: Types don't match PASSED



CheckoutWhiteBoxSample > WB Test: countBooksByType - available books counted PASSED



CheckoutWhiteBoxSample > WB Test: Unavailable books not counted FAILED

&#x20;   org.opentest4j.AssertionFailedError: Should return 0 for unavailable books not counted ==> expected: <0> but was: <1>

&#x20;       at app//org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)

&#x20;       at app//org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)

&#x20;       at app//org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)

&#x20;       at app//org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:150)

&#x20;       at app//org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:560)

&#x20;       at app//CheckoutWhiteBoxSample.testCountByType\_unavailable(CheckoutWhiteBoxSample.java:62)



blackBoxTest > T2: Unavailable book returns error code 2.0 > \[1] class Checkout FAILED

&#x20;   org.opentest4j.AssertionFailedError: Expected error code 2.0 for unavailable book for Checkout ==> expected: <2.0> but was: <0.0>

&#x20;       at app//org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)

&#x20;       at app//org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)

&#x20;       at app//org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)

&#x20;       at app//org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:86)

&#x20;       at app//org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1021)

&#x20;       at app//blackBoxTest.testUnavailableBook(blackBoxTest.java:117)



blackBoxTest > testBelowCheckoutLimit() PASSED



blackBoxTest > testFineBelowLimit() PASSED



blackBoxTest > testSuspendedPatron() PASSED



blackBoxTest > testCheckoutLimit() PASSED



blackBoxTest > T1: Successful checkout - available book, eligible patron > \[1] class Checkout PASSED



blackBoxTest > testFineAtLimit() PASSED



blackBoxTest > testSuccessfulCheckout() PASSED



blackBoxTest > testRejectedCheckout() PASSED



blackBoxTest > testFineAboveLimit() PASSED



whiteBoxTest > WB Test: Matches type - all books counted PASSED



whiteBoxTest > WB Test: countBooksByType - null type branch PASSED



whiteBoxTest > WB Test: countBooksByType - empty inventory PASSED



whiteBoxTest > WB Test: five loop iterations PASSED



whiteBoxTest > WB Test: Types don't match PASSED



whiteBoxTest > WB Test: countBooksByType - available books counted PASSED



whiteBoxTest > WB Test: Unavailable books not counted FAILED

&#x20;   org.opentest4j.AssertionFailedError: Should return 0 for unavailable books not counted ==> expected: <0> but was: <1>

&#x20;       at app//org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)

&#x20;       at app//org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)

&#x20;       at app//org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)

&#x20;       at app//org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:150)

&#x20;       at app//org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:560)

&#x20;       at app//whiteBoxTest.testCountByType\_unavailable(whiteBoxTest.java:62)



34 tests completed, 4 failed





In no more than 200 words, give a short verdict on the current code and name two things that should still be changed to improve its quality. If you think the code is already good, explain why.



There are still functional defects in how the book availability is handled by the system. The Checkout operations are succeeding for unavailable books when they should be returning false, and the countBooksByType() is counting unavailable books instead of excluding them. 
Two improvements that can be made is to fix the availability handling. The Checkout logic should verify the book is available before allowing a checkout. The inventory-counting methods (i.e. countBooksByType()) should consistently check the book's availability status. Fixing the availability handling will solve the black-box and white-box tests that are currently failing and will provide more true inventory amounts. 

Checkout continues to manage several tasks at once. Splitting and reducing the tasks in Checkout and creating additional classes to manage additional tasks will not only improve the code's maintainability, but it will make testing easier and allow future additions to the code easier. 

