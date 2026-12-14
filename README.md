**Seeking co-authors: multiversal computation as a mathematical system**

We want to define a formal model of computation whose machine spans k branches of a quantum multiverse, with k finite: a system that exists within the multiverse, not the whole of it.

**The model.** An input x is given once. In each of k branches, the same process F produces an output y_i = F(x, r_i), where r_i is that branch's outcome of the same random draw (in a language model, the token sampled at temperature T). An assembly A maps the multiset {y_1, ..., y_k} to one output z. A is symmetric: it never knows which branch gave which y_i. Cost is the computation performed in our branch.

**The conjecture.** There is such a machine whose output z is deeper, in Bennett's sense of logical depth, than the computation done in our branch can account for. Bennett's slow growth law says a fast process cannot turn a shallow object into a deep one, except with small probability. We expect that law to hold for the k-branch system as a whole, and the excess depth in our branch to be exactly what the other branches contributed.

**The limits we work with, not around.** No-signalling forbids a local observer from seeing anything arrive from another branch. It does not forbid an operation defined on the k-branch system as a whole: that is how Violaris (arXiv:2601.08102) obtains message exchange between two branches within standard quantum mechanics, under coherent control of both. The open question is whether an assembly A can play that role for k > 2, and whether its observer can be a token-generating model. No-cloning, the Holevo bound and the slow growth law are the other boundaries the model has to respect.

**What exists so far.** An identification of softmax sampling at temperature T with one side of a thermofield double, the state of a two-sided black hole, checked numerically; it makes sampling temperature a parameter of a two-sided state. Simulations of two 6-qubit chains in that state, where adding the coupling term lets a scrambled qubit cross, at up to 0.64 of a possible 2 bits.

**A first question with a clean null.** Does a symmetric assembly over k runs of a language model at temperature T yield outputs whose depth exceeds what k independent local runs could produce? If not, the depth of z stays within the local budget, and that answer is worth having too.

**Who.** Co-authors who would co-own the question and its answer, from quantum information, algorithmic information theory, or hands-on work with model sampling.

If you can name the result this has to work with, not around, write to manifold.passive359@passmail.com.
