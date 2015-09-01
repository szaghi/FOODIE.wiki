### Mathematical model

The Lorenz' equations system [1] is a non linear system of pure ODEs that retains a reasonable-complex behaviour: such a system, for a certain parameters-region exhibits a chaotic dynamics useful for testing FOODiE solvers.

The Lorenz' ODEs system can be written as:

![Lorenz system](./images/Lorenz-system.png)

The parameters set is constant and it is here selected as:

![Lorenz parameters](./images/Lorenz-parameters.png)

These values are chaos-inducing thus they magnify the eventual numerical inaccuracies of FOODiE solvers, see [2].

[1] *Deterministic Nonperiodic Flow*, Lorenz E.N., Journal of the Atmospheric Sciences, 1963, vol. 20, pp. 130--141, doi: http://dx.doi.org/10.1175/1520-0469(1963)020<0130:DNF>2.0.CO;2

[2] *Scientific software design: the object-oriented way*, Rouson, Damian, Jim Xia, and Xiaofeng Xu, Cambridge University Press, 2011

### FOODiE-aware solution

+ [FOODiE-compatible Lorenz' system definition](#foodie-compatible-lorenz'-system-definition)
  + [The Lorenz' state vector](#the-lorenz'-state-vector)
  + [The Lorenz' time derivative: the residuals function](#the-lorenz'-time-derivative:-the-residuals-function)
  + [The Lorenz' previous-time-steps update](#the-lorenz'-previous-time-steps-update)
  + [The Lorenz' operators overloading](#the-lorenz'-operators-overloading)
+ [FOODiE-based Lorenz' system integration](#foodie-based-lorenz'-system-integration)
	+ [Initialize the Lorenz' system with a proper initial condition;](#initialize-the-lorenz'-system-with-a-proper-initial-condition;)
	+ [Initialize the selected FOODiE's solver (if necessary)](#initialize-the-selected-foodie's-solver-(if-necessary))
	+ [Integrate the Lorenz' field over time](#integrate-the-lorenz'-field-over-time)

#### FOODiE-compatible Lorenz' system definition
Before apply a FOODiE solver for solving the above system the system itself must be defined accordingly to FOODiE's `type_integrand` abstract type (upon which each FOODiE's solver is based).

The proposed FOODiE-compatible Lorenz' system definition is:

```fortran
type, extends(integrand) :: lorenz
  !< Lorenz equations field.
  !<
  !< It is a FOODiE integrand class.
  private
  real(R_P), dimension(:,:), allocatable :: state        !< Solution vector, [1:state_dims,1:time_steps_stored].
  real(R_P)                              :: sigma=0._R_P !< Lorenz \(\sigma\).
  real(R_P)                              :: rho=0._R_P   !< Lorenz \(\rho\).
  real(R_P)                              :: beta=0._R_P  !< Lorenz \(\beta\).
  contains
    ! auxiliary methods
    procedure, pass(self), public :: init   !< Init field.
    procedure, pass(self), public :: output !< Extract Lorenz field.
    ! type_integrand deferred methods
    procedure, pass(self), public :: t => dLorenz_dt                                        !< Time derivate, resiuduals function.
    procedure, pass(self), public :: update_previous_steps                                  !< Update previous time steps.
    procedure, pass(lhs),  public :: integrand_multiply_integrand => lorenz_multiply_lorenz !< Lorenz * lorenz operator.
    procedure, pass(lhs),  public :: integrand_multiply_real => lorenz_multiply_real        !< Lorenz * real operator.
    procedure, pass(rhs),  public :: real_multiply_integrand => real_multiply_lorenz        !< Real * Lorenz operator.
    procedure, pass(lhs),  public :: add => add_lorenz                                      !< Lorenz + Lorenz oprator.
    procedure, pass(lhs),  public :: assign_integrand => lorenz_assign_lorenz               !< Lorenz = Lorenz.
    procedure, pass(lhs),  public :: assign_real => lorenz_assign_real                      !< Lorenz = real.
endtype lorenz
```
This Lorenz type embeds:

+ the 3 parameters values;
+ the Lorenz' *state* variable vector;
+ 2 auxiliary (helper) methods, not detailed here they being of minor interest;
+ all the `type_integrand` deferred methods that are necessary for the definition of a valid concrete extension of `type_integrand`.

##### The Lorenz' state vector
We chose to define the Lorenz' state vector as a *rank 2* array. In the first subscript there is the *state space dimension*, namely it has dimension equals to 3 containing the dependent state variables *v1, v2, v3*. In the second subscript are stored the current and the (eventually) previous time steps solution. The current time step solution is always the upper bound element of the second subscript. For example, let us consider to use a 2 time steps solver, the Lorenz' state vector has the following meaning:

+ `lorenz%state(:, 1)` => solution at time `n-1`
+ `lorenz%state(:, 2)` => solution at time `n`

It is worth to note that this definition allow us also to use a solver that involves only 1 time step, e.g. Runke-Kutta methods. In this case, the *state* array is allocated with only 1 time element that automatically corresponds to the upper bound of the second subscript. This is automatically accomplished by the `init` method.

##### The Lorenz' time derivative: the residuals function
The time derivative method `lorenz%t => dLorenz_dt` depends only on the state vector at time step considered, thus it is very simple to implement:

![Lorenz residuals](./images/Lorenz-residuals.png)

Using the above `lorenz` type definition it simply corresponds to:

```fortran
  pure function dLorenz_dt(self, n) result(dState_dt)
  !---------------------------------------------------------------------------------------------------------------------------------
  !< Time derivative of Lorenz field.
  !---------------------------------------------------------------------------------------------------------------------------------
  class(lorenz),          intent(IN) :: self      !< Lorenz field.
  integer(I_P), optional, intent(IN) :: n         !< Time level.
  class(integrand), allocatable      :: dState_dt !< Lorenz field time derivative.
  type(lorenz),     allocatable      :: delta     !< Delta state used as temporary variables.
  integer                            :: dn        !< Time level, dummy variable.
  !---------------------------------------------------------------------------------------------------------------------------------

  !---------------------------------------------------------------------------------------------------------------------------------
  ! preparing temporary delta
  allocate(delta)
  allocate(delta%state(1:size(self%state, dim=1), 1:size(self%state, dim=2)))
  ! Lorenz equations
  dn = size(self%state, dim=2) ; if (present(n)) dn = n
  delta%state(1, dn) = self%sigma * (self%state(2, dn) - self%state(1, dn))
  delta%state(2, dn) = self%state(1, dn) * (self%rho - self%state(3, dn)) - self%state(2, dn)
  delta%state(3, dn) = self%state(1, dn) * self%state(2, dn) - self%beta * self%state(3, dn)
  ! hold Lorenz parameters constant over time
  delta%sigma = 0.
  delta%rho = 0.
  delta%beta = 0.
  call move_alloc (delta, dState_dt)
  return
  !---------------------------------------------------------------------------------------------------------------------------------
  endfunction dLorenz_dt
```
Here `delta` is our residuals values that is finally copied into the `class(integrand) :: dState_dt` returning variable. As you can see, the residuals implementation has a very-high level syntax that is easy understand and maintain. It is worth to note that the Lorenz' parameters of the residuals function are set to zero: this avoids that the parameters change over time, because the residuals function *could* be summed to the field function by the ODE solver.

##### The Lorenz' previous-time-steps update
For multi-step (level) time solver (like the [[Adams-Bashforth|Adams-Bashforth-Schemes]] class) it is important to provide a method for update the previous time steps solution each time the current solution is integrated over one time step.

Using the above `lorenz` type definition it simply corresponds to:

```fortran
  pure subroutine update_previous_steps(self)
  !---------------------------------------------------------------------------------------------------------------------------------
  !< Update previous time steps.
  !---------------------------------------------------------------------------------------------------------------------------------
  class(lorenz), intent(INOUT) :: self !< Lorenz field.
  integer                      :: s    !< Time steps counter.
  !---------------------------------------------------------------------------------------------------------------------------------

  !---------------------------------------------------------------------------------------------------------------------------------
  do s=1, ubound(self%state, dim=2) - 1
    self%state(:, s) = self%state(:, s + 1)
  enddo
  return
  !---------------------------------------------------------------------------------------------------------------------------------
  endsubroutine update_previous_steps
```
It a simple round-cycle that copy the solution of step **n-s+1** into the **n-s** index, the solution of step **n-s+2** into the **n-s+1** index and so on until the current step **n**, **s** being the time steps used.

In the case you plan to not used multi-step solvers this method is not used, nevertheless it must be always implemented otherwise your Lorenz' definition is not a valid extension of the abstract type `type_integrand`. A simple implementation could be a *do nothing method*:
```fortran
  pure subroutine update_previous_steps(self)
  !---------------------------------------------------------------------------------------------------------------------------------
  !< FAKE update previous time steps for only non multi-step solvers.
  !---------------------------------------------------------------------------------------------------------------------------------
  class(lorenz), intent(INOUT) :: self !< Lorenz field.
  !---------------------------------------------------------------------------------------------------------------------------------

  !---------------------------------------------------------------------------------------------------------------------------------
  return
  !---------------------------------------------------------------------------------------------------------------------------------
  endsubroutine update_previous_steps
```

##### The Lorenz' operators overloading
ODE solvers typically involve operation between your integrand field (the Lorenz' system here) and numbers (in general reals) and other integrand field instances. This means that you must implement an almost complete set of operators methods for performing summation, multiplication, division, etc... Here we not provide more details on these methods, the interested readers can see the [tests suite](https://github.com/Fortran-FOSS-Programmers/FOODiE/tree/master/src/tests) sources.

#### FOODiE-based Lorenz' system integration
Let us now assume to integrate the above Lorenz' system by means of the [[Adams-Bashforth-Schemes]] class of solvers. The steps to this aim are very few:

##### Initialize the Lorenz' system with a proper initial condition;
```fortran
...
real(R_P), parameter :: sigma=10._R_P                   !< Lorenz' \(\sigma\).
real(R_P), parameter :: rho=28._R_P                     !< Lorenz' \(\rho\).
real(R_P), parameter :: beta=8._R_P/3._R_P              !< Lorenz' \(\beta\).
real(R_P), parameter :: initial_state(1:3)=[1., 1., 1.] !< Initial state.
type(lorenz)         :: attractor                       !< Lorenz field.
...
all attractor%init(initial_state=initial_state, sigma=sigma, rho=rho, beta=beta, steps=3)
```

##### Initialize the selected FOODiE's solver (if necessary)
The Adams-Bashforth solvers class must be initialized selecting the time steps used:
```fortran
...
type(adams_bashforth_integrator) :: ab_integrator !< Adams-Bashforth integrator.
...
call ab_integrator%init(steps=s)
```

##### Integrate the Lorenz' field over time
```fortran
do while(.not.finished)
  ...
  call ab_integrator%integrate(field=attractor, dt=0.01)
  ...
enddo
```

For a complete example see the [Lorenz' test](https://github.com/Fortran-FOSS-Programmers/FOODiE/tree/master/src/tests/lorenz).

