The inference engine is the brain of the **expert system**.

Inference commonly proceeds by:

- forward chaining
- backward chaining

# Forward chaining

**Forward chaining** or **data-driven** inference works from an initial state, and by looking at the conditions of the rules, calculate conclusions, possibly updating the knowledge base or working memory.

This continues until no more rules can be applied or some cycle limit is met, e.g.

![Forward chaining](https://github.com/VBrazhnik/Expert-System/blob/master/images/forward-chaining.svg)

Disadvantages of forward chaining:

- Many rules may be applicable. The whole process is not directed towards a goal.

# Backward chaining

**Backward chaining** or **goal-driven** inference works towards a final state, and by looking at the working memory to see if the goal already there. If not look at the conclusions of rules that will establish goal, and set up subgoals for achieving conditions of the rules.

This continues until some rule can be applied, apply to achieve goal state.

![Backward chaining](https://github.com/VBrazhnik/Expert-System/blob/master/images/backward-chaining.svg)

Advantage of backward chaining:

- Search is directed

Disadvantages of backward chaining:

- Goal has to be known

Source of information:

- [Introduction to AI — Week 2](https://www.cs.bham.ac.uk/~mmk/Teaching/AI/l2.html)
