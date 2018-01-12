Not supported:
- Matlab Coder (does not exist in octave)
- DynaSim GUI (there are gui capabilities but didn't explore how much different than matlab, I guess a lot, priority 0 here)
- Built-in solvers (solvers ode23 and ode45 exist in octave, it may be easy to support)

Not supported but does not require handling:
- parfor (`parfor` keyword exists and is just a `for` in octave currently)