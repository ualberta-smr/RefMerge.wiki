## Move + Rename Method/Move + Rename Method

**Transitivity**

* If the refactored method signature is the same as the original method signature of the other refactoring, then these are transitive refactoring operations. (For m1->m2 and m3->m4, if equalSignatures(m2,m3) & equalClasses(m2,m3), then m1->m4)

## Move + Rename Class/Move + Rename Method


**Combination**

* If the original class of the method refactoring is the same as the original class of the class refactoring, then the refactorings can be combined. (For m1->m2 and c1->c2, if equalClass(classOf(m1), c1) then classOf(m2) = c2). 

* Additionally, if the original class of the method refactoring is the same as the destination class of the class refactoring, then the refactorings can be combined. (For m1->m2 and c1->c2, if equalClass(classOf(m1), c2) then classOf(m1) = c1).

## Move + Rename Class/Move + Rename Class

**Transitivity**

* If the refactored class is the same as the original class of the other class refactoring, then these are transitive refactoring operations. (For c1->c2 and c3->c4, if equals(c2,c3), then c1->c4).

## Extract Method/Move+Rename Method

**Combination**

* If the extract method refactoring's source method is the same as the destination method for the method refactoring, they can be combined. (For m1->m2 and s->e, if equalSignatures(m2,s) and sameClass(m2,s), then m1->m2 and m1->e.

**Transitivity** 

* If the extracted method has the same signature as the refactored method, then this is transitive. (For m1->m2 and s->e, if equalSignature(m1,e) & sameClass(m1,e), then s->m2).

## Extract Method/Move + Rename Class


**Combination**

* If the extract method happens after the rename class, update the source method's class to the original class name. (For s->e and c1->c2, if sameClass(classOf(s),c2), then classOf(s) = c1).

* If the extract method happens before the rename class, update the extracted method's class to the renamed class name. (For s->e and c1->c2, if sameClass(classOf(e),c1), then classOf(e) = c2).

## Extract Method/Extract Method

* No interaction. 

## Inline Method/Move + Rename Method

**Combination** 

* If the destination method of the inline method refactoring is renamed, moved, or both, then update the destination method and keep the rename method refactoring. Keep the rename method refactoring because the destination method already exists, it's not a new element that's being created such as in extract method. (For m1 -> m2 & m3 inlined to m4, if sameMethod(m1,m4), then m1 -> m2 & m3 inlined to m2).

## Inline Method/Move + Rename Class

**Combination**

* If the method is inlined after the class has been refactored, update the original method's class to the original class. (For c1 -> c2 & m1 -> m2, if sameClass(classOf(m1), c2), then classOf(m1) = c1).

* If the method is inlined before the class has been refactored, update the destination method's class to the destination class. (For c1 -> c2 & m1 -> m2, if sameClass(classOf(m2), c1), then classOf(m2) = c2).

## Inline Method/Extract Method

* No interaction. 

## Inline Method/Inline Method

* No interaction. 

## Move + Rename Field/Move + Rename Field


* If the refactored field of the second refactoring is the same as the original field of the first refactoring, then this is transitive and can be combined. (c1.f1 -> c2.f2 & c2.f2 -> c3.f3, then c1.f1 -> c3.f3).

**Transitivity:**

## Rename + Move Field/Rename + Move Class

**Combination:**

* If the original class of the field refactoring is the same as the original class of the class refactoring, we need to update the field refactoring (For c1.f1 -> c1.f2 and c1 -> c2, then c1.f1 -> c2.f2).

* If the original class of the field refactoring is the same as the destination class of the class refactoring, then we need to update the field refactoring (c2.f1 -> c3.f2 and c1 -> c2, then c1 -> c3).

* Additionally, if the original class of the method refactoring is the same as the destination class of the class refactoring, then the refactorings can be combined. (For m1->m2 and c1->c2, if equalClass(classOf(m1), c2) then classOf(m1) = c1).

## Pull Up Method / Move + Rename Method

* If the pull up method refactoring happens before the rename + move method refactoring, update the pulled up method so it can be found in future checks and update the rename + move method refactoring's original signature so it can be found in conflict checks (C1.m1 pulled up to C2.m1 and C2.m1 -> C3.m2, then C1.m1 pulled up to C3.m2 and C1.m1 -> C3.m2).

* If the rename + move method refactoring happens before the pull up method refactoring, update the rename + move method refactoring's refactored method to the pulled up method's signature so it can be found in future checks and update the pull up method's original method location so it can be found in conflict checks (C1.m1 -> C2.m2 & C2.m2 pulled up to C3.m2, then C1.m1 -> C3.m2 and C1.m1 -> C1.m1 -> C3.m2). 

## Pull Up Method / Extract Method

**Combination**

* If the method is pulled up before the extract method refactoring happens, update the original location of the extract method refactoring's source method since extract method is inverted first.

## Pull Up Method / Inline Method

* No interaction. 

## Pull Up Method / Move + Rename Class

* If the pull up method refactoring happens after the class refactoring, update the corresponding method's location (C1 -> C2 & C3.m1 pulled up to C4.m2 & C2 = C3, then C1.m1 -> C4.m2).

* If the pull up method refactoring happens before the class refactoring, update the corresonding method's location (C1.m1 pulled up to C2.m2 & C3 -> C4 & C2 = C3, then C1.m1 pulled up to C4.m2).

## Push Down Method / Move + Rename Method

* If the push down method refactoring happens before the rename + move method refactoring, update the pushed down method so it can be found in future checks and update the rename + move method refactoring's original signature so it can be found in conflict checks (C1.m1 pushed down to C2.m1 and C2.m1 -> C3.m2, then C1.m1 pushed down to C3.m2 and C1.m1 -> C3.m2).

* If the rename + move method refactoring happens before the pull up method refactoring, update the rename + move method refactoring's refactored method to the pushed down method's signature so it can be found in future checks and update the push down method's original method location so it can be found in conflict checks (C1.m1 -> C2.m2 & C2.m2 pushed down to C3.m2, then C1.m1 -> C3.m2 and C1.m1 -> C1.m1 pushed down to C3.m2). 

## Push Down Method / Extract Method

**Combination**

* If the method is pulled up before the extract method refactoring happens, update the original location of the extract method refactoring's source method since extract method is inverted first.


## Push Down Method / Inline Method

* No interaction. 

## Push Down Method / Move + Rename Class

* If the push down method refactoring happens after the class refactoring, update the corresponding method's location (C1 -> C2 & C3.m1 pulled up to C4.m2 & C2 = C3, then C1.m1 -> C4.m2).

* If the push down method refactoring happens before the class refactoring, update the corresponding method's location (C1.m1 pulled up to C2.m2 & C3 -> C4 & C2 = C3, then C1.m1 pulled up to C4.m2).

## Push Down Method / Pull Up Method

* No interaction. 

## Pull Up Field / Move + Rename Field

**Combination**

* If the pull up field refactoring happens before the rename + move field refactoring, update the pulled up field so it can be found in future checks and update the rename + move field refactoring's original signature so it can be found in conflict checks (C1.f1 pulled up to C2.f1 and C2.f1 -> C3.f2, then C1.f1 pulled up to C3.f2 and C1.f1 -> C3.f2).

* If the rename + move field refactoring happens before the pull up field refactoring, update the rename + move field refactoring's refactored field to the pulled up field's signature so it can be found in future checks and update the pull up field's original field location so it can be found in conflict checks (C1.f1 -> C2.f2 & C2.f2 pulled up to C3.f2, then C1.f1 -> C3.f2 and C1.f1 -> C1.f1 -> C3.f2). 

## Pull Up Field / Move + Rename Class

**Combination**

* If the pull up field refactoring happens after the class refactoring, update the corresponding field's location for conflict detection (C1 -> C2 & C3.f1 -> C4.f2 & C2 = C3, then C1 -> C2 & C1.f1 -> C4.f2).

* If the pull up field refactoring happens before the class refactoring, update the corresponding field's location so it can be found in future simplification (C1.f1 -> C2.f2 & C3 -> C4 & C2 = C3, then C1.f1 -> C4.f2 & C3 -> C4).

## Push Down Field / Move + Rename Field

**Combination**

* If the push down field refactoring happens before the rename + move field refactoring, update the pushed down field so it can be found in future checks and update the rename + move field refactoring's original signature so it can be found in conflict checks (C1.f1 pushed down to C2.f1 and C2.f1 -> C3.f2, then C1.f1 pulled up to C3.f2 and C1.f1 -> C3.f2).

* If the rename + move field refactoring happens before the pushed down field refactoring, update the rename + move field refactoring's refactored field to the pushed down field's signature so it can be found in future checks and update the push down field's original field location so it can be found in conflict checks (C1.f1 -> C2.f2 & C2.f2 pushed down to C3.f2, then C1.f1 -> C3.f2 and C1.f1 -> C1.f1 -> C3.f2). 

## Push Down Field / Move + Rename Class

**Combination**

* If the push down field refactoring happens after the class refactoring, update the corresponding field's location for conflict detection (C1 -> C2 & C3.f1 pushed down to C4.f2 & C2 = C3, then C1 -> C2 & C1.f1 pushed down to C4.f2).

* If the push down field refactoring happens before the class refactoring, update the corresponding field's location so it can be found in future simplification (C1.f1 pushed down to C2.f2 & C3 -> C4 & C2 = C3, then C1.f1 pushed down to C4.f2 & C3 -> C4).

## Push Down Field / Pull Up Field

* No interaction. 

## Rename Package / Rename Package

**Transitivity**

* If the same package is renamed, then renamed again (p1 -> p2 & p2 -> p3, then p1 -> p3).

## Rename Package / Move + Rename Method

**Combination**

* If the package is renamed before the move + rename method refactoring, update the original method's package.

* If the package is renamed after the move + rename method refactoring, update the refactored method's package.

## Rename Package / Extract Method

**Combination**

* If the package is renamed before the extract method refactoring, update the source method's package.

* If the package is renamed after the extract method refactoring, update the extracted method's package.

## Rename Package / Inline Method

**Combination**

* If the package is renamed before the inline method refactoring, update the inlined method's package.

* If the package is renamed after the inline method refactoring, update the destination method's package.

## Rename Package / Push Down Method

**Combination**

* If the package is renamed before the push down method refactoring, update the original method's package.

* If the package is renamed after the push down method refactoring, update the destination's package.

## Rename Package / Pull Up Method

**Combination**

* If the package is renamed before the pull up method refactoring, update the original method's package.

* If the package is renamed after the pull up method refactoring, update the destination's package.

## Rename Package / Move + Rename Class

**Combination**

* If the package is renamed before the move + rename class refactoring, update the original class's package.

* If the package is renamed after the move + rename class refactoring, update the refactored class's package.

## Rename Package / Move + Rename Field

**Combination**

* If the package is renamed before the move + rename field refactoring, update the original field's package.

* If the package is renamed after the move + rename field refactoring, update the refactored field's package.

## Rename Package / Pull Up Field

**Combination**

* If the package is renamed before the pull up field refactoring, update the original field's package.

* If the package is renamed after the pull up field refactoring, update the destination's package.

## Rename Package / Push Down Field

**Combination**

* If the package is renamed before the push down field refactoring, update the original field's package.

* If the package is renamed after the push down field refactoring, update the destination's package.

## Rename Parameter / Move + Rename Method

**Combination**

* If the method is refactored before the rename parameter refactoring, update the destination method for future simplification checks and update the original parameter's location (C1.m1.p1 -> C2.m2.p1 & C3.m2.p1 -> C4.m2.p2 & C2 = C3, then C1.m1.p1 -> C2.m2.p2 & C1.m1.p1 -> C4.m2.p2).

* If the method is refactored after the rename parameter refactoring, update the original method for conflict checks and update the destination parameter for future simplification checks.

## Rename Parameter / Inline Method

**Combination** 

* If the inline method happens before the parameter refactoring and the parameter refactoring is performed on the target method, then  update the original parameter's location and update the target method signature.

* If the inline method happens before the parameter refactoring and the parameter refactoring is performed on the source method, then update the original parameter's location and update the source method signature.

* If the inline method happens after the parameter refactoring, then the parameter refactoring is performed on the target method and we need to update the target method's method signature and update the original parameter's signature.

## Rename Parameter / Extract Method

**Combination**

* If the extract method happens before the parameter refactoring and the parameter refactoring is performed on the source method, then update the original parameter's location and update the source method signature.

* If the extract method happens after the parameter refactoring and the parameter refactoring is performed on the extracted method, then update the original parameter's location and update the extract method signature.

* If the extract method happens after the parameter refactoring and the parameter refactoring is performed on the source method, then update the destination parameter's location and update the original source method signature.

## Rename Parameter / Pull Up Method

**Combination**

* If the rename parameter refactoring happens after the pull up method refactoring, then update the original parameter's location and update the pull up method's refactored method.

* If the rename parameter refactoring happens before the pull up method refactoring, then update the refactored parameter's location and update the original method's parameter.

## Rename Parameter / Push Down Method

**Combination**

* If the rename parameter refactoring happens after the push down method refactoring, then update the original parameter's location and update the push down method's refactored method.

* If the rename parameter refactoring happens before the push down method refactoring, then update the refactored parameter's location and update the original method's parameter.

## Rename Parameter / Rename Parameter

**Transitivity** 

* If two rename parameter refactorings are performed on the same parameter, combine the two rename parameter refactorings (C1.m1.p1 -> C2.m2.p2 & C3.m3.p3 -> C4.m4.p4 & equalSignature(m2, m3) & equalParameter(p2, p3), then C1.m1.p1 -> C4.m4.p4).

# Simplification Logic for Unsupported Refactorings for Method Level Completeness

## Reorder Parameter / Move + Rename Method

**Combination**

* If the method was refactored before the reorder parameter refactoring, update the destination method's parameter order. 

* If the method was refactored after the reorder parameter refactoring, update the original method's parameter order.

## Reorder Parameter / Extract Method

**Combination**

* If the method was extracted before the reorder parameter refactoring, update the destination method's parameter order. 

* If the method was extracted after the reorder parameter refactoring, update the original method's parameter order.

## Reorder Parameter / Inline Method

**Combination**

* If the method was inlined before the reorder parameter refactoring, update the destination method's parameter order. 

* If the method was inlined after the reorder parameter refactoring, update the original method's parameter order.

## Reorder Parameter / Pull Up Method

**Combination**

* If the method was pulled up before the reorder parameter refactoring, update the destination method's parameter order. 

* If the method was pulled up after the reorder parameter refactoring, update the original method's parameter order.

## Reorder Parameter / Push Down Method

**Combination**

* If the method was pushed down before the reorder parameter refactoring, update the destination method's parameter order. 

* If the method was pushed down after the reorder parameter refactoring, update the original method's parameter order.

## Change Parameter Type / Move + Rename Method

**Combination**

* If the method was refactored before the change parameter type refactoring, update the destination method's parameter's type. 

* If the method was refactored after the change parameter type refactoring, update the original method's parameter's type.

## Change Parameter Type / Extract Method

**Combination**

* If the method was extracted before the change parameter type refactoring, update the destination method's parameter's type. 

* If the method was extracted after the change parameter type refactoring, update the original method's parameter's type.

## Change Parameter Type / Inline Method

**Combination**

* If the method was inlined before the change parameter type refactoring, update the destination method's parameter's type. 

* If the method was inlined after the change parameter type refactoring, update the original method's parameter's type.

## Change Parameter Type / Pull Up Method

**Combination**

* If the method was pulled up before the change parameter type refactoring, update the destination method's parameter's type. 

* If the method was pulled up after the change parameter type refactoring, update the original method's parameter's type.


## Change Parameter Type / Push Down Method

**Combination**

* If the method was pushed down before the change parameter type refactoring, update the destination method's parameter's type. 

* If the method was pushed down after the change parameter type refactoring, update the original method's parameter's type.

## Add Parameter / Move + Rename Method

**Combination**

* If the method was refactored before the add parameter refactoring, update the destination method's signature with the new parameter. 

* If the method was refactored after the add parameter refactoring, remove the parameter from the original method's signature.

## Add Parameter / Extract Method

**Combination**

* If the method was extracted before the add parameter refactoring, update the destination method's signature with the new parameter. 

* If the method was extracted after the add parameter refactoring, remove the parameter from the original method's signature.

## Add Parameter / Inline Method

**Combination**

* If the method was inlined before the add parameter refactoring, update the destination method's signature with the new parameter. 

* If the method was inlined after the add parameter refactoring, remove the parameter from the original method's signature.

## Add Parameter / Pull Up Method

**Combination**

* If the method was pulled up before the add parameter refactoring, update the destination method's signature with the new parameter. 

* If the method was pulled up after the add parameter refactoring, remove the parameter from the original method's signature.

## Add Parameter / Push Down Method

**Combination**

* If the method was pushed down before the add parameter refactoring, update the destination method's signature with the new parameter. 

* If the method was pushed down after the add parameter refactoring, remove the parameter from the original method's signature.

## Remove Parameter / Move + Rename Method

**Combination**

* If the method was refactored before the remove parameter refactoring, remove the parameter from the destination method's signature. 

* If the method was refactored after the remove parameter refactoring, update the original method's signature by adding the old parameter.

## Remove Parameter / Extract Method

**Combination**

* If the method was extracted before the remove parameter refactoring, remove the parameter from the destination method's signature. 

* If the method was extracted after the remove parameter refactoring, update the original method's signature by adding the old parameter.

## Remove Parameter / Inline Method

**Combination**

* If the method was inlined before the remove parameter refactoring, remove the parameter from the destination method's signature. 

* If the method was inlined after the remove parameter refactoring, update the original method's signature by adding the old parameter.

## Remove Parameter / Pull Up Method

**Combination**

* If the method was pulled up before the remove parameter refactoring, remove the parameter from the destination method's signature. 

* If the method was pulled up after the remove parameter refactoring, update the original method's signature by adding the old parameter.

## Remove Parameter / Push Down Method

**Combination**

* If the method was pushed down before the remove parameter refactoring, remove the parameter from the destination method's signature. 

* If the method was pushed down after the remove parameter refactoring, update the original method's signature by adding the old parameter.

