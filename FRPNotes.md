Welcome to the FunctionalReactiveProgrammingNotes wiki!


Problems with Observer pattern
- Unpredictable Order
- Missed first event
- Messy State
- Threading issues
- Leaking Listeners
==> compounding complexity 

- 
Unpred Order

How do we decide what order events arrive ?

--
Messy state 

= Brittle non-composable state machine

= Coding mistake ==> illegal states

Threading issues
= Race conds
= Typical soln : use 1 thread

Event Driven Code is naturally //lel why throw away

Accidental Recursion:
+++

ill defined semantics

=> unpredictable behavior

++

### What is compositionality 

```
A and B are compositional if 
    - The complexity of A + B is sum of complexities of A and B
```

++

Program complexity increases exponentially with size


++

SCALABILITY WALL

++

Event based code only. (often where problems are.)

++

Drop-in replacement
- easy to read
- composable / modular

++
 
Not all or nothing 

++
























