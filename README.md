This repository contains examples of SimPy discrete-event simulation (DES) models instrumented with structured event logging for animation and analysis.

You can now install the [vidigi](https://pypi.org/project/vidigi/) package directly to access the animation functionality.

More details are available in the [vidigi repository](https://github.com/bergam0t/vidigi) and [documentation](https://bergam0t.github.io/vidigi/vidigi_docs/).

---

# Project Overview

This project demonstrates how to transform event traces from process-based DES models into clear, interactive visualizations.

The core workflow is:
- run a SimPy model,
- record a standardized event log at key state transitions,
- map events to spatial coordinates,
- render system evolution over time using Plotly animations.

The repository focuses on event-driven system dynamics and structural process modeling, with examples spanning emergency care, elective surgery, and community mental health pathways.

# Mathematical Formulation

Let the simulation state at time \(t\) be:
- \(X(t)\): active entities (patients/clients) and their pathway stage,
- \(Q_k(t)\): queue content/ordering for stage \(k\),
- \(R_m(t)\): status of resource unit \(m\) (idle or allocated),
- \(A(t)\): event history accumulated up to time \(t\).

The model evolves through timestamped events from a finite event set
\(\mathcal{E}=\{\texttt{arrival}, \texttt{queue}, \texttt{resource\_use}, \texttt{resource\_use\_end}, \texttt{depart}\}\),
where each event produces a state transition
\[
(X, Q, R, A) \rightarrow (X', Q', R', A').
\]

Operationally:
- arrival events initialize entity state,
- queue/resource events encode waiting and service dynamics,
- departure events terminate entity trajectories.

A complete trajectory is therefore represented as an ordered event sequence, which is sufficient to reconstruct system behavior for both analysis and animation.

# Modeling Assumptions

- Time is event-driven and advanced by SimPy process scheduling.
- Entity pathways are represented as discrete stages with explicit transitions.
- Queue and service behavior are inferred from logged events rather than from implicit simulator internals.
- Individual resource identity matters for visualization of occupancy; therefore, resources are wrapped so each service unit has a persistent ID.
- At minimum, each entity must have both `arrival` and `depart` records to ensure bounded animation state and correct lifecycle tracking.
- Distributional assumptions (arrivals, service durations, branching probabilities) are scenario-specific and controlled in each example model.

# Computational Approach

## 1) Resource representation

For per-unit tracking, standard pooled resources are replaced by `simpy.Store` containers holding `CustomResource` objects with an `id_attribute`.

```python
class CustomResource(simpy.Resource):
    def __init__(self, env, capacity, id_attribute=None):
        super().__init__(env, capacity)
        self.id_attribute = id_attribute

beds = simpy.Store(env)
for i in range(number_of_beds):
    beds.put(CustomResource(env, capacity=1, id_attribute=i + 1))
```

Resources are acquired with `.get()` and returned with `.put()` so resource IDs remain observable in the event log.

## 2) Event logging contract

The animation pipeline expects tabular logs with fields such as:
`patient`, `pathway`, `event_type`, `event`, `time`, and optionally `resource_id`.

```python
event_log.append(
    {
        'patient': unique_entity_identifier,
        'pathway': 'Revision',
        'event_type': 'resource_use',
        'event': 'post_surgery_stay_begins',
        'time': env.now,
        'resource_id': bed.id_attribute,
    }
)
```

Supported `event_type` values are:
- `arrival_departure`
- `queue`
- `resource_use`
- `resource_use_end`

At least `arrival_departure` plus one of (`queue`) or (`resource_use` and `resource_use_end`) is required.

## 3) Event-position mapping

Each event label is mapped to plot coordinates and labels via a dataframe.
For service events, the optional `resource` field links an event to a scenario attribute containing resource capacity.

```python
event_position_df = pd.DataFrame([
    {'event': 'triage_wait_begins', 'x': 160, 'y': 400, 'label': 'Waiting for<br>Triage'},
    {'event': 'triage_begins', 'x': 160, 'y': 315, 'resource': 'n_triage', 'label': 'In Triage'},
    {'event': 'exit', 'x': 670, 'y': 330, 'label': 'Exit'},
])
```

## 4) Animation generation

Two usage patterns are available:
- one-step: `animate_activity_log()`
- staged pipeline: `reshape_for_animations()` -> `generate_animation_df()` -> `generate_animation()`

The staged pipeline is useful when you need custom preprocessing or additional control over the rendered output.

# Why This Helps

Compared with static summary metrics alone, event-trace visualization makes system behavior easier to inspect under varying parameters, including:
- queue growth and depletion,
- bottlenecks and idle capacity,
- branching pathway effects,
- end-to-end flow through multi-stage structures.

# Creating Visualizations from an Existing Model

To adapt an existing SimPy model, two core changes are required:
1. use identifiable resource units (for example, via `simpy.Store` + `CustomResource`),
2. add structured logging at key transitions: `arrival`, queue/service begin/end, and `depart`.

Without complete lifecycle logging (especially missing departures), the per-frame active set can grow indefinitely and degrade runtime performance.

# Example Models Included

The visualization approach has been applied to several model structures:
- Minor injuries pathway with branching logic and custom background layout.
- Elective surgery pathway with operating-theatre and bed constraints.
- Community mental health assessment model with urgency highlighting.
- Pooled-clinic community assessment model showing home-vs-other clinic balancing.
- Community assessment-and-treatment pathway with waiting, booking, and follow-up loops.

Example animations:

- **Minor injuries pathway**: branching logic with custom background layout.

https://github.com/hsma-programme/Teaching_DES_Concepts_Streamlit/assets/29951987/1adc36a0-7bc0-4808-8d71-2d253a855b31

- **Elective surgery pathway**: theatre and bed constraints.

https://github.com/Bergam0t/simpy_visualisation/assets/29951987/12e5cf33-7ce3-4f76-b621-62ab49903113

- **Community mental health assessment**: urgency highlighting.

https://github.com/Bergam0t/simpy_visualisation/assets/29951987/80467f76-90c2-43db-bf44-41ec8f4d3abd

- **Pooled-clinic community assessment**: home-vs-other clinic balancing.

https://github.com/Bergam0t/simpy_visualisation/assets/29951987/9f1378f3-1688-4fc1-8603-bd75cfc990fb

- **Community assessment and treatment**: waiting, booking, and follow-up loops.

https://github.com/Bergam0t/simpy_visualisation/assets/29951987/1cfe48cf-310d-4dc0-bfc2-3c2185e02f0f

# Source Models and Related Projects

## Emergency Department (Treatment Centre) model
Monks T, Harper A, Anagnoustou A, Allen M, Taylor S. (2022), Open Science for Computer Simulation

- https://github.com/TomMonks/treatment-centre-sim
- Layout code: https://github.com/hsma-programme/Teaching_DES_Concepts_Streamlit

## Hospital Efficiency Project model
Harper A, Monks T. *Hospital Efficiency Project Orthopaedic Planning Model Discrete-Event Simulation* [Computer software]. https://doi.org/10.5281/zenodo.7951080

- https://github.com/AliHarp/HEP/tree/main

## Simulation model with scheduling example
Monks T.

- https://github.com/health-data-science-OR/stochastic_systems
- https://github.com/health-data-science-OR/stochastic_systems/tree/master/labs/simulation/lab5
