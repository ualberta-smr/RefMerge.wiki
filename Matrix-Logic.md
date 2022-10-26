# Move + Rename Method/Move + Rename Method

## Conflict Logic

**Naming Conflict:**

* If the original method signatures are the same in the same class and the new signatures are different, then there is a naming conflict. 

* If the original method signatures are different and the new signatures are the same inside of the same class, then there is a naming conflict.

**Accidental Overload Conflict:**

* If the original names and signatures are different, and the new names are the same in the same class or classes with an inheritance relationship, then there is accidental overloading.

**Accidental Override Conflict:**

* If the methods originally do not override but override after the refactorings, this can be an accidental override. 

## Dependence

* There can be dependence if one refactoring type is rename method specifically, while the other is move method. In this case, if the original method signatures are the same and in the same class, then there is dependence.

## Simplification Logic

**Transitivity**

* If the refactored method signature is the same as the original method signature of the other refactoring, then these are transitive refactoring operations. (For m1->m2 and m3->m4, if equalSignatures(m2,m3) & equalClasses(m2,m3), then m1->m4)

# Move + Rename Class/Move + Rename Method

## Dependence Logic

* If the original class of the method refactoring is the same as the original class of the class refactoring, this is a case of ordering dependence.  (For m1->m2 & c1->c2, if sameClass(classOf(m1),c1) then classOf(m2) = c2).

## Simplification Logic

**Combination**

* If the original class of the method refactoring is the same as the original class of the class refactoring, then the refactorings can be combined. (For m1->m2 and c1->c2, if equalClass(classOf(m1), c1) then classOf(m2) = c2). 

* Additionally, if the original class of the method refactoring is the same as the destination class of the class refactoring, then the refactorings can be combined. (For m1->m2 and c1->c2, if equalClass(classOf(m1), c2) then classOf(m1) = c1).

# Move + Rename Class/Move + Rename Class

## Conflict Logic

**Naming Conflict:** 

* If the original classes are the same and the new classes differ, either by name or location, then two conflicting refactorings were performed to the class that result in a naming conflict. (For c1->c2 and c3->c4, if sameClass(c1,c3) & !sameClass(c2,c4), then conflict).

* If the original classes differ but are the same class after the refactorings, then there is a naming conflict. (For c1->c2 and c3->c4, if !sameClass(c1,c3) & sameClass(c2,c4), then conflict).

## Dependence Logic

* If the original class is the same (has the same name and package) and one class refactoring is a rename class and the other is a move class, then there is dependence. 

## Simplification Logic

**Transitivity**

* If the refactored class is the same as the original class of the other class refactoring, then these are transitive refactoring operations. (For c1->c2 and c3->c4, if equals(c2,c3), then c1->c4).

# Extract Method/Move+Rename Method

## Conflict Logic

**Naming Conflict:**

* If the refactored method and extracted method are in the same class and have the same signature, then there is a naming conflict.

**Accidental Overload Conflict:**

* If the refactored method and extracted method are in the same class, have the same name, but have different signatures, then there is accidental overloading. Additionally, if they have the same name and different signatures in classes that have an inheritance relationship, this is an example of accidental inheritance overloading.

**Accidental Override Conflict:**

* If the refactored method and extracted method are in classes that inherit each other and the method signatures are the same, then htere is accidental overriding.
 
## Dependence Logic

* If the original method has the same signature as the source method and they exist in the same class, then there is ordering dependence. 

## Simplification Logic

**Combination**

* If the extract method refactoring's source method is the same as the destination method for the method refactoring, they can be combined. (For m1->m2 and s->e, if equalSignatures(m2,s) and sameClass(m2,s), then m1->m2 and m1->e.

**Transitivity** 

* If the extracted method has the same signature as the refactored method, then this is transitive. (For m1->m2 and s->e, if equalSignature(m1,e) & sameClass(m1,e), then s->m2).

# Extract Method/Move + Rename Class

## Dependence Logic

* If the class of the source method is the same as the original class in the class refactoring, then there is ordering dependence. (For s->e and c1->c2, if sameClass(classOf(s),c1), then classOf(e) = c2).

* If the class of the extracted method is the same as the original class in the class refactoring, then there is ordering dependence. (For s->e and c1->c2, if sameClass(classOf(e),c1), then classOf(e) = c2).

## Simplification Logic

**Combination**

* If the extract method happens after the rename class, update the source method's class to the original class name. (For s->e and c1->c2, if sameClass(classOf(s),c2), then classOf(s) = c1).

* If the extract method happens before the rename class, update the extracted method's class to the renamed class name. (For s->e and c1->c2, if sameClass(classOf(e),c1), then classOf(e) = c2).

# Extract Method/Extract Method

## Conflict Logic

**Naming Conflict:**

* If the extracted methods are in the same class and have the same signature, then there is a naming conflict. 

**Accidental Overload Conflict:**

* If the extracted Methods are in the same class and have the same name but have different signatures, then there is an accidental overload conflict.

* If the extracted methods have the same name and are in different classes that have an inheritance relation but have different signatures, then there is an accidental inheritance overload conflict. 

**Accidental Override Conflict:**

* If the extracted methods are in different classes and have the same signature, then there is an accidental override conflict. 

**Overlapping Fragments Conflict:**

* If the extract method refactorings have the same source method, we need to check for overlapping code fragments. If any code fragment in one extracted method equals a code fragment in the other, then there are overlapping code fragments and performing both refactorings will result in a conflict. 

# Inline Method/Move + Rename Method

## Conflict Logic

**Naming Conflict:**

* If the original methods are the same, then this has to be a conflict because the same method is being deleted on one branch while being moved or renamed on the other branch. (For m1 inlined to m2 & m3 -> m4, if sameMethod(m1,m3), then conflict).

## Dependence

* If the destination method of the inline method refactoring is moved or renamed by the other branch, then this is a dependence relationship. (For m1 inlined to m2 & m3 -> m4, if sameMethod(m2,m3), then m1 inlined to m3 & m3 -> m4).

## Simplification Logic

**Combination** 

* If the destination method of the inline method refactoring is renamed, moved, or both, then update the destination method and keep the rename method refactoring. Keep the rename method refactoring because the destination method already exists, it's not a new element that's being created such as in extract method. (For m1 -> m2 & m3 inlined to m4, if sameMethod(m1,m4), then m1 -> m2 & m3 inlined to m2).

# Inline Method/Move + Rename Class

## Dependence Logic

* If the destination method if the inline method refactoring's class is renamed, moved, or both, then there is a dependence relationship. (For m1 inlined to m2 & c1 -> c2, if sameClass(classOf(m2),c1), then m1 in c1 inlined to m2 in c2).

## Simplification Logic

**Combination**

* If the method is inlined after the class has been refactored, update the original method's class to the original class. (For c1 -> c2 & m1 -> m2, if sameClass(classOf(m1), c2), then classOf(m1) = c1).

* If the method is inlined before the class has been refactored, update the destination method's class to the destination class. (For c1 -> c2 & m1 -> m2, if sameClass(classOf(m2), c1), then classOf(m2) = c2).

# Inline Method/Extract Method

## No conflicts, dependence, or transitivity occur.

# Inline Method/Inline Method

## Dependence

* If the destination method on one branch is the source method on the other, then there is a dependence relationship. (For m1 inlined to m2 & m3 inlined to m4, if sameMethod(m2,m3), then we need to replay m1 inlined to m2 before m3 inlined to m4).

# Move + Rename Field/Move + Rename Field

## Conflict Logic

**Naming Conflict:**

* If the name of the fields are the same in the same class and after being refactored, the field names are different or in different classes, a naming conflict occurred (c1.f1 -> c1.f2 & c1.f1 -> c1.f3 OR c1.f1 -> c2.f1 & c1.f1 -> c1.f2).

* If two different fields are refactored to the same name in the same class, a naming conflict occurred (c1.f1 -> c2.f2 & c3.f3 -> c2.f2).

**Accidental Shadowing Conflict:** 

* If two fields in two different classes that have an inheritance relationship are refactored to the same name, it is possible that accidental shadowing has happened (c1.f1 -> c1.f2 & c2.f3 -> c2.f2 Where isSubSuperClass(c1,c2)).

## Dependence Logic

* If the refactorings are exclusively move and rename field and they are the same original field, then they can be combined (c1.f1 -> c1.f2 & c1.f1 -> c2.f1, then c1.f1 -> c2.f2).

## Simplification

* If the refactored field of the second refactoring is the same as the original field of the first refactoring, then this is transitive and can be combined. (c1.f1 -> c2.f2 & c2.f2 -> c3.f3, then c1.f1 -> c3.f3).

**Transitivity:**

# Rename + Move Field/Rename + Move Class

## Simplification

**Combination:**

* If the original class of the field refactoring is the same as the original class of the class refactoring, we need to update the field refactoring (For c1.f1 -> c1.f2 and c1 -> c2, then c1.f1 -> c2.f2).

* If the original class of the field refactoring is the same as the destination class of the class refactoring, then we need to update the field refactoring (c2.f1 -> c3.f2 and c1 -> c2, then c1 -> c3).

* Additionally, if the original class of the method refactoring is the same as the destination class of the class refactoring, then the refactorings can be combined. (For m1->m2 and c1->c2, if equalClass(classOf(m1), c2) then classOf(m1) = c1).

# Pull Up Method / Move + Rename Method

## Conflict Logic

**Naming Conflict**

* If the original method involved in the pull up method refactoring is moved to a separate location or renamed (C1.m1 pulled up to C2.m1 & C1.m1 -> C3.m3).

* If a pull up method refactoring results in the same method signature as a move + rename method refactoring (C1.m1 pulled up to C2.m1 & C3.m2 -> C2.m1).

**Accidental Overload Conflict**

* If a pull up method refactoring and move + rename method refactoring result in two methods in the same class with the same name but different signatures.

**Accidental Override Conflict** 

* If a pull up method refactoring and move + rename method refactoring occur in two classes in an inheritance relationship and result in an override relationship that did not previously exist.

## Simplification Logic

* If the pull up method refactoring happens before the rename + move method refactoring, update the pulled up method so it can be found in future checks and update the rename + move method refactoring's original signature so it can be found in conflict checks (C1.m1 pulled up to C2.m1 and C2.m1 -> C3.m2, then C1.m1 pulled up to C3.m2 and C1.m1 -> C3.m2).

* If the rename + move method refactoring happens before the pull up method refactoring, update the rename + move method refactoring's refactored method to the pulled up method's signature so it can be found in future checks and update the pull up method's original method location so it can be found in conflict checks (C1.m1 -> C2.m2 & C2.m2 pulled up to C3.m2, then C1.m1 -> C3.m2 and C1.m1 -> C1.m1 -> C3.m2). 

# Pull Up Method / Extract Method

# Pull Up Method / Inline Method

# Pull Up Method / Move + Rename Class

# Push Down Method / Move + Rename Method

# Push Down Method / Extract Method

# Push Down Method / Inline Method

# Push Down Method / Move + Rename Class

# Push Down Method / Pull Up Method

# Pull Up Field / Move + Rename Field

## Conflict Logic

**Naming Conflict**

* If the original field involved in the pull up field refactoring is moved to a separate location or renamed (C1.f1 pulled up to C2.f1 & C1.f1 -> C3.f3).

* If a pull up field refactoring results in the same field signature as a move + rename field refactoring (C1.f1 pulled up to C2.f1 & C3.f2 -> C2.f1).

**Accidental Shadow Conflict**

* If a pull up field refactoring and move + rename field refactoring result in classes that have an inheritance relationship and a shadow relationship that originally wasn't there (C1.f1 pulled up to C2.f1 & C3.f2 -> C4.f3 & isSuperClass(C2,C4)).


## Simplification Logic

* If the pull up field refactoring happens before the rename + move field refactoring, update the pulled up field so it can be found in future checks and update the rename + move field refactoring's original signature so it can be found in conflict checks (C1.f1 pulled up to C2.f1 and C2.f1 -> C3.f2, then C1.f1 pulled up to C3.f2 and C1.f1 -> C3.f2).

* If the rename + move field refactoring happens before the pull up field refactoring, update the rename + move field refactoring's refactored field to the pulled up field's signature so it can be found in future checks and update the pull up field's original field location so it can be found in conflict checks (C1.f1 -> C2.f2 & C2.f2 pulled up to C3.f2, then C1.f1 -> C3.f2 and C1.f1 -> C1.f1 -> C3.f2). 

# Pull Up Field / Move + Rename Class

# Push Down Field / Move + Rename Field

# Push Down Field / Move + Rename Class

# Push Down Field / Pull Up Field

# Rename Package / Rename Package

## Conflict Logic

**Naming Conflict**

* If the rename package refactorings rename the original package to two different names (p1 -> p2 & p1 -> p3).

* If the rename package refactorings rename two packages to the same name (p1 -> p3 & p2 -> p3).

## Simplification Logic

* If the same package is renamed, then renamed again (p1 -> p2 & p2 -> p3, then p1 -> p3).

**Transitivity**

# Rename Package / Move + Rename Method

## Simplification Logic

**Combination**

# Rename Package / Extract Method

## Simplification Logic

**Combination**

# Rename Package / Inline Method

## Simplification Logic

**Combination**

# Rename Package / Push Down Method

## Simplification Logic

**Combination**

# Rename Package / Pull Up Method

## Simplification Logic

**Combination**

# Rename Package / Move + Rename Class

## Simplification Logic

**Combination**

# Rename Package / Move + Rename Field

## Simplification Logic

**Combination**

# Rename Package / Pull Up Field

## Simplification Logic

**Combination**

# Rename Package / Push Down Field

## Simplification Logic

**Combination**

# Rename Parameter / Move + Rename Method



# Rename Parameter / Inline Method

# Rename Parameter / Extract Method

# Rename Parameter / Pull Up Method

# Rename Parameter / Push Down Method

