We divide our current task into 3 main stages, with an initial stage of setup.

0. Create testing framework allowing us to experiment with Selective Synaptic Dampening (SSD) 
    - May potentially want to expand to other machine unlearning (MUL) frameworks
1. Identify a method for obtaining adversarial examples after running SSD on a SIMPLE network
    - Ideally something based on the Fisher information; unclear on how to generate the examples so far
2. From these examples get a set of constraints on the model
    - Model needs to follow properties that basically ensure such examples can't be constructed
3. Input these constraints and other needed items into a constraint solver like Z3
    - Admittedly this part is more up-in-the-air for, but effectively we'd use this constraint solver to demonstrate that we can find a set of adversarial examples for any given model given the previous constraints (assuming it doesn't fit them).

- SSD Paper: https://arxiv.org/abs/2308.07707