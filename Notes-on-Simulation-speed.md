### IDEAS: Slow linear buiding + non-linear HVAC + discrete control

Time t
n variables y(t)
m(=n) equations F(y,t)

`0 = H(x,z,t)` -> Algebraic equations, are solved first using the known state values
`der(x) = G(x,z,t)` -> Differential equations (states brake algebraic loops)

### 1st step: solve algebraic equations

### 2nd steps: solving differential equation

1) Alias variables are eliminated
2) Sequential equations are solved (=cheap)
3) Linear algebraic loops are solved with constant coefficients (=cheap)
* `annotation(evaluate=true)` hardcodes the inverse of A in equation Ax=b whereby the parameter cannnot be changed any more after translation
* `evaluate=true` in command line sets this for all variables in the model
4) Linear algebraic loops are solved with non-constant coefficients (requires 1 iteration)
5) Non-linear algebraic loops are solved (requires many iterations)
* Always with a Newton-solver
* Requires for every step the residual, the Jacobian (i.e. derivatives)
6) Mixed algebraic loops are loved (requirs many iterations)
* e.g. use of TAir is more efficient for hysteresis control compared to TRad, because it's directly connected to a state and not to an algebraic equation (causing an algebraic loop)

### 3rd step: time integration of der(x)

* here, explicit Euler (fixed time step) solvers need a short enough timestep to avoid oscillation, typically 10 times as small as smallest time stamp. Implicit Euler (fixed time step) don't have this problems, but may lead to large sets of equations. Dymola's `Euler` solver is explicit
* Higher order implicit methods (`Radau`, `LSodar`, `Dassl`) have a variable step due to polynomial approximation of the derivative. This is more expensive per step, but requires less steps.
* Performance of the implicit solver can be checked at the number of F-evaluations which indicates the number of integration iterations during all step.
* Sources of small time constants can be 'tau' in e.g. the pumps
Here: 'tau' in e.g. the pumps , if you set `energyDynamics = false`, the state is removed from this model, tau is ignored and the outlet equals the inlet
Also: the filter has a `riseTime`, which can be cancelled by the boolean
* High order explicit method with variable step is `Dopri45`
* Implicit solvers use Euler methods which require derivatives, which can be done with a numerical or analytical Jacobian (the latter doesn't work for modelica functions or algorithms)

C = N.k (number of iteration times cost of iteration)
* If you remove states: N goes down, but k goes up
* Advanced.GenerateBlockTimers = true gives more information

### Algebraic loops, e.g. fluid loop

* Number of nonliner systems of equations + after manipulation: the last one indicates from how many he needs the derivative, and this is most important
* Thermal enthalpy calculation: Or you add states, or you set `allowFlowReversal = false` which gives allows forward solving of the loop because the flow direction is known.
* Pressure drop: in advanced, if `from_dp = true` it computes the mass flow rate from the pressure. In parallel circuits, dp is equal so setting `from_dp = true` reduces the system size to 1. If you have pipes in series, the mass low rate is equal for both where `from_dp = false` is advantageous.
* If a variable `a = b/c`, with `c` a parameter it's evaluated every step checking if `c` isn't equal to 0. If you make `d=1/c` a parameter and compute `a = b*d`, it's not.
* Don't use `Dassl` when you have a lot of events
* Events cut down the potential of large time steps in implicit integrators

You can remove the pressure drop in bypasses by setting `dp_nominal = 0`, which decouples the circuits

**Gain from explicit integrator**
* The need to set all time constants > 60s or so.
* Set one enthalpy-state in each `allowFlowReversal=false` loop

For further details see:
Jorissen, F., Wetter, M., & Helsen, L. (2015). Simulation Speed Analysis and Improvements of Modelica Models for Building Energy Simulation. In 11th International Modelica Conference (pp. 59–69). Paris, France. doi:10.3384/ecp1511859