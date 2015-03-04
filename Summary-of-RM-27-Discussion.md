Request for Modification (RM) number 27 is currently being discussed by the Language Board (see [https://github.com/overturetool/language/issues/27 GitHib issue]). This page tries to summarise the problem and debate around the solution.

'''Problem:''' ''The encapsulation principles of object-orientation clash with writing predicates over objects in VDM10.''

Object-orientation strongly recommends that objects have private instance variables that are accessed through operations. In VDM10 however, such access operations cannot be called in pre-conditions or other predicates, severely limiting the utility of pre-conditions in object-oriented models (and hinders PO genertor work). In the original VDM++ definition, operation calling in pre-conditions was allowed, however no checks were performed as to whether or not these operations modified the state of the object.

==Comparison with VDM-SL==

Operations with pre- and post-conditions generate pre_op and post_op ''functions'' in VDM-SL. These functions are passed ''copies'' of the system state as mk_Sigma records. The function implementation then makes individual named items in the state record parameter available as local names. This means that the function body can refer to (say) "x" directly, where x is a state member. For example:
<pre>
state Sigma of
    x : nat
end

op: nat ==> ()
op(a) == ...
pre x > a;

-- The pre_op function is actually like this, passed an argument and mk_Sigma state record
pre_op: nat * Sigma +> bool
pre_op(a, sigma) ==
    let x = sigma.x in
        x > a   -- Body of the "pre" clause here, apparently reading state values
</pre>

Post-conditions are similar, except that there are two mk_Sigma arguments, one for the old~ state and one for the new. The point is, in both pre- and post-conditions, the entire state of the system is made available to the body of the function, so it can reason about state values, but as the state is just an argument, the functions are still referentially transparent even though they appear to read state data.

But things are more complicated with VDM++. The system state comprises "self", plus multiple objects that an operation can reference, and possibly static data in multiple classes. There is no single mk_Sigma structure that can be passed to pre_op and post_op, and there is no definition of what the pre/post_op functions look like in VDM++. Tool implementations vary: VDMTools does not generate these functions; VDMJ does, but uses an unusual map of names to values to attempt to pass the state. But we have not been able to think of a simple way to pass the entire state of the system, such that (say) a post_op function could reason about the state in objects other than itself. The grammar of "ext" clauses does not allow anything other than a simple identifier to be used either!

It may be that even the VDM-SL scheme is not sufficient in all cases. For example, in a specification comprising two modules, A and B, if an operation in A calls an operation in B to retrieve some of B's state, the post-condition of the A operation is still only passed A's state, not the state of B. Therefore the post clause cannot directly reason about B's state names, nor can it call operations in B to retrieve that state as it is a function (besides, we may want to reason about the old~ value of state). It is possible to use pre/postcondition quotation (calling another operation's pre/post_op functions from within a pre/post_op), but these are only predicates, they cannot return the value of a state variable. So to use quotation successfully, the external module's operations would have to have pre/post clauses that exactly match the tests needed by the operation quoting them. Besides, quotation from module B requires a SigmaB value to pass, and there is no such state value currently passed to pre/post_op functions in module A.

==Example==

The following minimal <code>Stack</code> class has a single <code>Pop</code> operation to remove an item from the stack: 

<pre>class Stack

instance variables

private s: seq of int;

operations

public Pop: () ==> int
Pop() == let h = hd s in (
  s := tl s;
  return h
)
pre s <> [];

public IsEmpty: () ==> bool
IsEmpty() == s = []

end Stack</pre>

The following class has a <code>Stack</code> instance variable and an operation that uses the <code>Stack</code>. The pre-condition calls <code>stack.IsEmpty()</code> to check if <code>Pop</code> can be called. This is '''not''' valid in VDM10, but was valid in VDM++:

<pre>class UseStack

instance variables

private stack: Stack;

operations

public PopStack: () ==> int
Pop() == stack.Pop()
pre not stack.IsEmpty()

end UseStack</pre>

==Current Workarounds==

* The relevant instance variables can be declared public and accessed directly.
* This breaks encapsulation. 

==Proposed Solutions==

===Allow read-only operations to be called in function contexts ===

This is the solution proposed in the original RM. This would involve re-enabling the functionality from the original VDM++ definition, but introduce restrictions on the operations that can be called. There has been a lot of discssion around the nature of such restrictions and the implications of such a change. For the purposes of the debate, these operations are called "pure" (the term used in the RM and in [http://www.eecs.ucf.edu/~leavens/JML/jmlrefman/jmlrefman_7.html#SEC60 JML]). Suggestions include:

* Pure operations must not write to any variables (read-only).
* Pure operations should be marked, either with a new keyword or using the existing externals clause.
* Pure operations must not throw exceptions.
* Pure operations must terminate.
* Pure operations must be executed instantaneously (atomically) when called from pre/post.
* Pure operations must not affect history counters, when called from pre/post (#req, #act, #fin)

One important point is that the execution of a pre/postcondition must not affect the behaviour of the specification. This can become quite subtle, and the last two points above are concerned with this (time and history counters are side effects). Some implications raised about this solution include:

* This solution maintains encapsulation, but breaks referential transparency. This might also hinder future proof work.
* This solution works with inheritance, since subclasses can overrite pure operations to change their implementation.
* Should calls to pure operations be allowed in all function contexts (or invariants, or only pre-post conditions)?

===Allow pre-conditions to break encapsulation===

An alternative proposal briefly discussed during is to allow pre-conditions to have public access to instance variables in other classes. 

* This breaks encapsulation in a more limited way.
* This doesn't work with inheritance, since subclasses are not required to use the same internal structure.

===Enable pre-condition quotation===

A third alternative proposed during RM discussion. VDM-SL allows pre-conditions to be 'quoted' in other contexts, by definig Boolean functions for each pre-condition that can be called elsewhere. Enabling the same in VDM The <code>Stack</code> example could then be realised as follows:

<pre>public PopStack: () ==> int
Pop() == stack.Pop()
pre stack.pre-Pop()</pre>

* This maintains encapsulation and allows objects to be reasoned about in terms of their declared interfaces.
* It is still necessary to explore all consequences of this, and if there are parts of the problem this solution doesn't solve.
