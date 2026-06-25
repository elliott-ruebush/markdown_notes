TODO: some of the analogies feel a bit silly
TODO: double check for especially unhelpful LLM-y bits
TODO: define the purpose of this doc and any necessary terms (e.g. smell)
TODO: PR review guidelines
TODO: when to use classes vs. free functions (storing state/instance vars)
OVERALL GOAL: make this something we can keep in the repo?


# Software Architecture for Scientific Modeling: A Practical Crash Course

## Core Mental Model

> **Separate the science from the plumbing.**

Your scientific model should answer:

* What equations are we solving?
* What assumptions are we making?

Everything else—files, plotting, configuration, logging, databases, parallelization—is supporting infrastructure.

---

## 1. Separation of Concerns

**Idea:** Separate scientific logic from infrastructure.

```python
def load_dem(path: Path) -> np.ndarray: ...
def run_model(dem: np.ndarray, params: ModelParams) -> Results: ...
def plot_results(results: Results) -> None: ...
```

The science should not care:

* Where data came from
* How results are displayed
* Where outputs are written

**Analogy:** A laboratory has separate spaces for sample preparation, measurement, and analysis.

---

## 2. Single Responsibility Principle (SRP)

**Idea:** A function should do one thing well.

Bad:

```python
def process_site(site_dir: Path) -> None:
    dem = load_dem(site_dir)
    met = load_met(site_dir)
    results = run_model(dem, met)
    create_plots(results)
    write_report(results)
```

Better:

```python
def load_inputs(site_dir: Path) -> Inputs: ...
def run_model(inputs: Inputs) -> Results: ...
def create_plots(results: Results) -> None: ...
def write_report(results: Results) -> None: ...
```

**Rule of thumb:**

> Can I describe the function without using the word "and"?

---

## 3. Testable Code

**Idea:** Design code so scientific logic can be tested independently.

Good:

```python
def attenuation(
    distance_m: float,
    source_level_db: float,
) -> float:
    ...
```

Easy to test:

```python
assert attenuation(100.0, 80.0) == expected
```

Harder:

```python
def calculate_site_results(site_dir: Path) -> None:
    ...
```

because it depends on files, directories, plotting, and other infrastructure.

Scientists often think of testing as a software engineering activity, but it is really:

> **Scientific validation automation.**

---

## 4. Dependency Injection / Explicit Dependencies

**Idea:** Don't hide dependencies (the variables a function/class needs). Pass them in explicitly.
This makes it easier to test code and more clear where an input comes from.

Bad:

```python
def run_model() -> Results:
    dem = load_dem("dem.tif")
    ...
```

Good:

```python
def run_model(
    dem: np.ndarray,
    meteorology: MetData,
) -> Results:
    ...
```

Benefits:

* Easier testing
* Easier reuse
* Easier reproducibility
* Easier to swap datasets or algorithms

**Analogy:** A microscope accepts slides from outside rather than having a specimen permanently attached.

---

## 5. Pure Functions

**Idea:** Same inputs → same outputs.

```python
def sound_speed(
    temperature_c: float,
) -> float:
    ...
```

Avoid hidden state:

* Global variables
* Random numbers without seeds
* Implicit file reads
* Hidden configuration

Pure functions are one of the biggest contributors to reproducibility.

---

## 6. Configuration Over Code Changes

**Idea:** Change model settings without editing source code.

```toml
[model_settings]
resolution = 30
max_distance = 10000
```

rather than:

```python
MAX_DISTANCE = 10000
```

buried somewhere in a script.

**Analogy:** Adjusting instrument settings instead of rebuilding the instrument.

---

## 7. Interfaces and Swappable Components

**Idea:** The model should depend on capabilities, not specific implementations.

```python
class PropagationModel(Protocol):
    def predict(
        self,
        inputs: Inputs,
    ) -> Results: ...
```

Different implementations can then be swapped into the same workflow:

```python
NMSimPropagation()
Iso9613Propagation()
ExperimentalPropagation()
```

**Analogy:** Different lenses on the same camera body.

This becomes valuable when scientists ask:

> "Can we compare Algorithm A versus Algorithm B?"

without rewriting the entire pipeline.

---

## 8. Reproducibility

A model run should be defined by:

* Code version
* Input data version
* Parameters
* Random seed
* Software environment

The goal:

> Someone else should be able to reproduce your result a year later.

---

## 9. Naming and Documentation

Prefer:

```python
sound_speed_m_per_s: float
```

over:

```python
ss: float
```

Document:

* Units
* Assumptions
* Coordinate systems
* Valid ranges

Code is written once, then it's read many times.

---

## A Simple Architecture Pattern

```text
Configuration
      ↓
Input Data
      ↓
Preprocessing
      ↓
Core Scientific Model
      ↓
Validation / Tests
      ↓
Outputs
```

Keep the **core scientific model** independent from:

* File systems
* Plotting libraries
* Databases
* User interfaces
* Cloud infrastructure

---

## Five Questions to Ask Yourself

1. Can I swap the input data source without changing model code?
2. Can I test the scientific calculations without reading files?
3. Does each function do one thing?
4. Can someone reproduce this run next year?
5. If requirements change, do I know exactly where to modify the code?

If the answer is "yes," the architecture is probably on the right track.
