# Summary

We are compiling the strategies we are using in this page so we can keep track of the pros and cons for each one. 

# Fine-grained Vs. Coarse-grained

## Fine-grained (In Use)

We are currently using the fine-grained approach of looking at refactoring operations in each commit between the base and parent commit. 

**Pros:**

* We are able to consider refactoring operations that might not be detected in a coarse-grained approach

**Cons:**

* We need to preserve the ordering of refactoring operations through the commit history

# Logic Matrix Design

## Double Dispatch with Visitor Pattern

We can use the visitor pattern to emulate double dispatch. This allows us to determine which logic cell in the matrix to use without using if statements. We need to create a visitor and element class for each refactoring and there must be a method in the visitor and element classes for every type of refactoring.

**Pros:**

* It does not use if statements. 

* It follows an existing design pattern.

**Cons:**

* It has duplicate dispatch calls which makes maintaining the code more difficult.

* We need to update existing classes which makes scaling increasingly difficult. 

## Double Dispatch with Enumeration

We can use an enumeration to get the ordered value of each refactoring that we add. We use this value to determine which refactoring is the element refactoring and visitor refactoring. This removes duplicate dispatches and by using a visitor superclass, we remove unused visits. 

**Pros:**

* It uses one if statement

* It removes duplicate methods in the elements and visitors, making maintaining the code easier.

* This means we do not need to update existing elements, improving scalability. 

**Cons:**

* We are not following the visitor pattern, making it less intuitive to add new refactorings.

* We still need to update existing visitors, so scalability still is not great.

## Double Dispatch Using Dispatcher/Receiver and Enumeration (In Use)

This is the approach we are currently using.

We can move the dispatches to the logic cells from the elements to the visitors. To avoid confusion, we renamed the visitors to receivers. We still use classes to dispatch to the correct receiver and to avoid confusion, we renamed elements to dispatchers. We still use enumeration to choose which refactoring becomes the dispatcher or receiver and this allows us to avoid duplicate dispatches. We do not need to update existing dispatchers or receivers when adding a new refactoring. 

**Pros: 

* There is only one if statement. 

* There are no duplicate or redundant methods which allows for easy maintainability. 

* There is no need to update existing dispatchers or receivers which improves the scalability. 

**Cons:**

* We still need to add a new dispatcher and receiver for each refactoring.

* This does not follow any existing design patterns. It is not an intuitive design.

* We need to update the receiver superclass and enumeration. 

# Git Merge

## Commit Refactoring Changes (In Use)

We are currently committing the refactoring changes for each branch and merging those changes. We undo the left branch commits, add the changes, and commit the changes. We repeat the same steps for the right branch. We currently use "RefMerge" as the commit message for each commit so the user knows that the commits are not part of their history. 

**Pros:**

* We do not need to save copies of the left, right, and base versions to different folders.

* We can use the IntelliJ Git API.

* We use actual Git merge.

**Cons:**

* We cannot change the Git merge algorithm.

## Git merge-file

We could use git merge-file to merge each file individually. We would need a version of the file in the left commit, right commit, and base commit. 

**Pros:**

* We do not need to create a commit on each branch

**Cons:**

* We need to copy the left version, right version, and base version to temporary directories. 

* We cannot change the algorithm in merge-file.