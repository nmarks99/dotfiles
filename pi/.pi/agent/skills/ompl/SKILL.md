---
name: ompl
description: Build C++ and Python applications with the Open Motion Planning Library (OMPL), including geometric and control planning, state spaces, validity checking, goals, planners, optimization, path handling, and application integration. Use when writing, debugging, or reviewing user code that consumes OMPL.
---

# OMPL Application Development

Use this skill for applications that consume OMPL. Do not use it for modifying
OMPL itself, implementing new OMPL planners, or maintaining Python bindings.

## Start With The Problem Model

Before writing code, establish:

1. Whether the problem is geometric or control-based.
2. The state variables and their topology.
3. State bounds and control bounds.
4. What makes a state and a motion valid.
5. Whether the goal is a state, region, or set of sampleable states.
6. Whether any feasible path is sufficient or path quality must be optimized.
7. Whether the target language is C++ or Python.

Use geometric planning when a path through state space is sufficient and a
separate system can turn it into an executable trajectory. Use control planning
when planning must respect dynamics or differential constraints and the result
must contain controls and durations.

OMPL does not provide application geometry, collision checking, robot models,
inverse kinematics, or trajectory parameterization. Connect those through state
validity checking, motion validation, propagation, goals, and objectives.

## Prefer SimpleSetup

Use `ompl::geometric::SimpleSetup` or `ompl::control::SimpleSetup` unless the
application needs direct planner lifecycle control, multiple queries over a
retained roadmap, or unusual `ProblemDefinition` manipulation.

A normal geometric workflow is:

1. Construct the state space.
2. Set all required bounds.
3. Construct `geometric::SimpleSetup`.
4. Install the state validity checker.
5. Configure motion-validation resolution when using discrete validation.
6. Set start and goal states, with an intentional goal tolerance.
7. Optionally set an optimization objective and planner.
8. Solve and inspect `PlannerStatus`.
9. Simplify only if appropriate.
10. Validate and consume the resulting path.

A normal control workflow adds:

1. Construct a control space associated with the state space.
2. Set control bounds.
3. Install a state propagator or ODE-based propagator.
4. Set propagation step size and control-duration limits deliberately.
5. Consume a `PathControl` without discarding its controls and durations.

Use the lower-level stack only when needed:

```text
StateSpace
  -> SpaceInformation
  -> ProblemDefinition
  -> Planner
  -> setup()
  -> solve()
```

All objects in that stack must use compatible state and control spaces.

## Choose The State Space Correctly

Prefer an existing state space whose topology matches the system:

- `RealVectorStateSpace` for bounded Euclidean variables.
- `SO2StateSpace` for a periodic angle.
- `SO3StateSpace` for 3D rotation.
- `SE2StateSpace` for planar rigid-body pose.
- `SE3StateSpace` for spatial rigid-body pose.
- `DubinsStateSpace` or `ReedsSheppStateSpace` for curvature-constrained cars.
- `CompoundStateSpace` for products of independently meaningful spaces.

Do not represent periodic angles as ordinary bounded real values without a
specific reason. Set bounds on every bounded real-vector component. Bounds also
affect sampling, maximum extent, validation resolution, and automatically chosen
planner parameters, so avoid unnecessarily broad bounds.

In C++, prefer `ompl::base::ScopedState` in application code. Raw states
allocated with `allocState()` must be released by the matching space or
`SpaceInformation`. Cast a raw state only to the type belonging to the state
space that allocated it.

In Python, use `allocState()` and let Python manage the returned state lifetime.
Do not manually call `freeState()` for Python-managed states. `ScopedState` is
not exposed in Python.

## Validity Is Application Code

Always provide a problem-specific state validity checker unless all states are
genuinely valid. Without one, OMPL uses `AllValidStateValidityChecker`.

Validity checkers and custom motion validators must be thread-safe because some
planners invoke them concurrently. Avoid mutating shared environment state from
these callbacks. Snapshot or synchronize changing world data outside the hot
path.

The default `DiscreteMotionValidator` checks interpolated states. Its resolution
is a fraction of the state space's maximum extent, not an absolute physical
distance:

```cpp
ss.getSpaceInformation()->setStateValidityCheckingResolution(fraction);
```

Choose the fraction from obstacle scale and system geometry. Too coarse can
accept colliding motions; too fine can dominate planning time. If the application
has continuous collision checking, provide a custom `MotionValidator` instead.

Check start and goal validity before treating planner failure as a planner issue.
After solving, check the path again, especially after simplification or with a
finer independent collision policy.

## Represent Goals Deliberately

Use the richest suitable goal representation:

- `GoalState` for one target state.
- `GoalStates` for multiple target states.
- `GoalRegion` for a satisfaction region with a distance function.
- `GoalSampleableRegion` when valid goal states can be sampled.
- `GoalLazySamples` when goal generation is expensive.

Bidirectional planners generally need a sampleable goal. A generic `Goal` may
therefore be incompatible with an otherwise reasonable planner.

Set goal tolerances intentionally. An effectively zero tolerance is usually
wrong for physical systems. Do not confuse a successful `PlannerStatus` with an
exact solution: boolean success can include approximate solutions. Compare with
`PlannerStatus::EXACT_SOLUTION` when exact goal satisfaction is required.

## Select A Planner By Requirements

Do not claim that one planner is universally best. Start with a planner family
that matches the application, then benchmark representative problems.

- Use `RRTConnect` as a practical geometric feasibility baseline.
- Use PRM-family planners for repeated queries where roadmap reuse is valuable.
- Use RRT*, PRM*, BIT*, AIT*, EIT*, or another optimizing planner when solution
  quality matters and additional planning time is available.
- Use projection-based planners such as KPIECE only with a meaningful projection.
- Use planners from `ompl::control` for control problems; geometric planners do
  not enforce dynamics.

Let `SimpleSetup` choose a default planner when there is no evidence supporting
a manual choice. Configure planner parameters before setup. Confirm that a
planner used in Python is actually registered in the current bindings rather
than assuming full C++ API parity.

Repeated calls to `solve()` continue from existing planner data. Call `clear()`
to reset the search. For multi-query planners, inspect whether `clearQuery()` is
more appropriate than discarding reusable structures.

## Configure Control Planning Explicitly

A control application must define:

- A state space and state bounds.
- A `ControlSpace` and control bounds.
- A state propagator.
- A propagation step size.
- Minimum and maximum control durations.
- State and motion validity policy.

The propagator receives a state, control, and duration and must write a complete
result state. Ensure propagated states obey topology requirements and are either
bounded or rejected as invalid.

For ODE-based systems, the ODE computes derivatives, not the next state. Use a
post-propagation callback where necessary to normalize angles, enforce bounds,
or copy state components not handled by the integrator. Choose integration and
propagation steps based on dynamics accuracy, collision checking, and runtime.

Do not accept implicit defaults for propagation step size or control duration in
production code. They may be unrelated to the system's physical time scale.

## Configure Optimization Consistently

Attach the objective to the same `SpaceInformation` used by the problem and use
an optimizing planner. Common objectives include path length, mechanical work,
state cost integrals, clearance, and weighted combinations.

For a custom objective, ensure these operations form a consistent cost algebra:

- Identity and infinite costs.
- Cost comparison.
- Cost combination.
- State and motion costs.
- Any cost-to-go heuristic.

OMPL minimizes costs by default. A heuristic must be admissible for the actual
objective. Do not reuse a path-length heuristic for an unrelated objective.

Optimizing planners normally continue after the first solution. Select a time,
cost-threshold, exact-solution, or convergence termination condition that matches
the application's goal. Inspect objective cost separately from geometric path
length.

## Handle Paths Safely

After solving:

1. Distinguish exact, approximate, timeout, invalid-start, and invalid-goal status.
2. Obtain a solution only after verifying that one exists.
3. Call `Path::check()` or perform stronger application validation.
4. Simplify only if the application permits geometric post-processing.
5. Revalidate after simplification.
6. Interpolate only for denser output or checking; interpolation does not make a
   path safer or dynamically feasible.
7. Preserve controls and durations from `PathControl` when execution needs them.

A geometric path is not automatically a time-parameterized, dynamically
feasible trajectory. Convert it through the application's trajectory generation
and execution layer.

## C++ Application Integration

Use the exported CMake target:

```cmake
find_package(ompl CONFIG REQUIRED)
target_link_libraries(my_target PRIVATE ompl::ompl)
```

Use namespace aliases in implementation files when helpful:

```cpp
namespace ob = ompl::base;
namespace og = ompl::geometric;
namespace oc = ompl::control;
```

Follow the installed OMPL version's headers and generated package configuration.
Do not copy private implementation details from OMPL into an application.

For a geometric application, use this structure rather than starting from the
lower-level planner API:

```cpp
auto space = std::make_shared<ob::SE2StateSpace>();
ob::RealVectorBounds bounds(2);
bounds.setLow(-10.0);
bounds.setHigh(10.0);
space->setBounds(bounds);

og::SimpleSetup ss(space);
ss.setStateValidityChecker([](const ob::State *state) {
    const auto *pose = state->as<ob::SE2StateSpace::StateType>();
    return collisionFree(pose->getX(), pose->getY(), pose->getYaw());
});

ob::ScopedState<ob::SE2StateSpace> start(space);
ob::ScopedState<ob::SE2StateSpace> goal(space);
// Fill start and goal here.
ss.setStartAndGoalStates(start, goal, goalTolerance);

const ob::PlannerStatus status = ss.solve(timeLimit);
if (status == ob::PlannerStatus::EXACT_SOLUTION)
{
    ss.simplifySolution();
    const og::PathGeometric &path = ss.getSolutionPath();
    if (!path.check())
        throw std::runtime_error("OMPL returned an invalid path");
}
```

Adapt the validity callback, state values, tolerance, planner, and error handling
to the application. Do not retain references to temporary environment objects in
callbacks stored by `SimpleSetup`.

## Python Application Integration

Import namespace modules conventionally:

```python
from ompl import base as ob
from ompl import geometric as og
from ompl import control as oc
```

Prefer `SimpleSetup` and built-in C++ classes. Python callbacks are appropriate
at application boundaries such as state validity and propagation, but frequent
Python/C++ crossings are expensive. Avoid Python subclasses of low-level hot-path
classes when a callback or built-in class is available.

C++ threads calling Python callbacks can deadlock or crash on conventional
Python builds. Do not combine parallel planner behavior with Python callbacks
unless the threading and interpreter-lock behavior is understood and tested.

Keep callback dependencies alive for the complete planning operation. Verify
Python availability with the installed module or this repository's binding
registration and tests. The Python API mirrors C++ closely, but not every class,
overload, or planner is necessarily exposed.

## Debugging Checklist

When planning fails or returns a bad path, check in this order:

1. State topology and dimensionality are correct.
2. All state and control bounds are set and non-degenerate.
3. Start and goal are in bounds and valid.
4. Goal tolerance is realistic.
5. The goal representation is compatible with the planner.
6. Validity callbacks read the expected concrete state type.
7. Motion-validation resolution can detect the smallest relevant obstacle.
8. Control propagation uses correct units, duration, and complete state updates.
9. The planner supports the problem and objective.
10. The termination condition allows enough work.
11. Approximate solutions are not being mistaken for exact ones.
12. Simplification or downstream conversion did not invalidate the result.

Because sampling-based planning is stochastic, do not diagnose correctness from
one seed or compare planners using one run. Use deterministic unit tests for
validity, propagation, bounds, goals, and costs; use repeated runs or OMPL's
benchmarking tools for planner behavior.

## Repository References

Consult these files before inventing an API or copying an old example:

- `doc/markdown/genericPlanning.md`: core setup lifecycle.
- `doc/markdown/workingWithStates.md`: state access and ownership.
- `doc/markdown/stateValidation.md`: state and motion validation.
- `doc/markdown/goalRepresentation.md`: goal hierarchy.
- `doc/markdown/planners.md`: planner capabilities.
- `doc/markdown/plannerTerminationConditions.md`: stopping policies.
- `doc/markdown/optimalPlanning.md`: optimizing planners.
- `doc/markdown/optimizationObjectivesTutorial.md`: objectives.
- `doc/markdown/odeint.md`: control propagation with ODEs.
- `doc/markdown/python.md`: current Python practices and limitations.
- `doc/markdown/benchmark.md`: statistically meaningful comparisons.
- `demos/RigidBodyPlanning.cpp`: basic C++ geometric setup.
- `demos/RigidBodyPlanning.py`: basic Python geometric setup.
- `demos/RigidBodyPlanningWithControls.cpp`: control setup.
- `tests/pytests/`: current Python API usage.
- `py-bindings/python.cpp` and `py-bindings/*/init.h`: authoritative Python
  registration when availability is uncertain.

Prefer current headers and tests over stale external snippets. If documentation,
demos, and binding code disagree, verify behavior against the installed OMPL
version and treat the binding registration as authoritative for Python symbols.
