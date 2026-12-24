# ❄️ Optimal Data Center Cooling

**Solution to MATLAB & Simulink Challenge Project #196 — [Optimal Data Center Cooling](https://github.com/mathworks/MATLAB-Simulink-Challenge-Project-Hub/tree/main/projects/Optimal%20Data%20Center%20Cooling)**

<div align="center">

![Competition](https://img.shields.io/badge/Competition-MathWorks%20Global%20Student%20Challenge%202026-blue)
![Category](https://img.shields.io/badge/Category-Sustainability%20%26%20Renewable%20Energy-green)
![MATLAB](https://img.shields.io/badge/MATLAB-R2026b-orange?logo=mathworks)
![Simulink](https://img.shields.io/badge/Simulink%20%2B%20Simscape%20Fluids-blue?logo=mathworks)

</div>

A better controller cuts the cooling electricity of a simulated liquid cooled
server room in Jakarta by **35 %** compared with a thermostat, with every
temperature inside its limits. Total carbon falls by **3.7 %**, because the
servers themselves use most of the electricity. A fault detector finds degraded
equipment while the temperatures still look normal.

All numbers come from simulation with synthetic load and weather.

**Contents:** [Problem](#-the-problem) · [System](#-the-system) ·
[Controllers](#-three-controllers) · [Results](#-results) ·
[Fault detection](#-fault-detection) · [Run it](#-how-to-run) ·
[Documents](#-repository-structure) · [Limits](#%EF%B8%8F-limits)

## 📌 The problem

Cooling is a large and avoidable part of the electricity a data centre uses. It
must keep servers within safe temperatures while both the computing load and the
weather change. How much energy and carbon can a better controller save, in a
hot and humid climate?

## 🧩 The system

200 servers (144 kW at full load) on a water loop. A dry cooler with a fan
rejects the heat to the outdoor air, and a trim chiller takes over when the air
is too warm.

```mermaid
flowchart LR
    subgraph loop [Water loop]
        direction LR
        P[Pump] -->|cool water| S[Servers and<br/>cold plates]
        S -->|warm water| D[Dry cooler<br/>and fan]
        D --> C[Trim chiller]
        C --> B[Buffer tank]
        B --> P
    end
    W([Outdoor weather]) --> D
    W --> C
    L([Server load]) --> S
    K{{Controller}} -->|fan command| D
    K -->|chiller command| C
    S -.->|temperatures| K
    loop -.->|measurements| F{{Fault detector}}
```

The plant is built in Simulink with Simscape Fluids. Server power depends on
utilization **and** temperature, because hot chips leak more. Two limits must
hold: servers at most 75 °C, and supply water between 25 and 32 °C.

![Plant model](Images/plant_model.png)

## 🎛️ Three controllers

| | How it decides | Why it is here |
|---|---|---|
| **Thermostat** | switches fan and chiller on and off around fixed water temperatures | the baseline of the project brief |
| **PI** | raises the fan, then the chiller, in proportion to how close a temperature is to its limit | shows what smooth control alone gains |
| **MPC** | every 5 minutes, uses a model to plan the cheapest commands for the next hour, and corrects the model from measurements | shows what a model and a forecast add |

All three act on the same plant under the same limits, over five scenarios:
nominal day, peak load, heat wave, load spike and a combined worst case.

## 📊 Results

Totals over the five scenarios (five simulated days):

| Controller | Cooling energy | Total CO₂ | Chiller starts | Minutes outside limits |
|---|---|---|---|---|
| Thermostat (baseline) | 1878 kWh | 11 550 kg | 212 | 0 |
| PI | 1353 kWh (−28 %) | 11 203 kg (−3.0 %) | 75 | 0 |
| MPC with forecast | 1221 kWh (−35 %) | 11 119 kg (−3.7 %) | 32 | 0 |

![Cooling energy](docs/results/comparison_energy.png)

The worst case day, a heat wave with every server at full load from 13:00:

![Temperatures and cooling power](docs/results/comparison_temperatures.png)

The answers to the two questions of the project brief:

**Does the performance envelope grow?** Largest number of servers, as a factor of
the design (144 kW IT peak), that the same cooling equipment keeps within limits
over a day, not counting the first hour of the run:

| Controller | S2 peak load | S5 worst case |
|---|---|---|
| Thermostatic baseline | 1.11 (160 kW) | 1.08 (155 kW) |
| PI | 1.53 (220 kW) | 1.28 (185 kW) |
| MPC, no forecast | 1.56 (225 kW) | 1.30 (187 kW) |
| MPC, forecast | 1.56 (225 kW) | 1.30 (187 kW) |

Yes: compared with the thermostat, the MPC carries about 40 % more IT load on a
normal peak day and 21 % more in the worst case. PI gets almost as far.

**What is the difference in carbon footprint?** If every day were the nominal
day, the MPC would avoid about 29 t CO₂ per year compared with the thermostat and
6 t compared with PI.

Three findings that matter as much as the savings:

- **Most of the gain needs no forecast and no model.** PI alone gives 28 of the
  35 points.
- **The forecast itself adds almost nothing** on this plant: the MPC saves the
  same with no forecast, an imperfect one or a perfect one.
- **The MPC needs to correct its model.** Without that correction, a model that
  is 10 % wrong about the servers led to hours above the temperature limit.

Details: [docs/evaluation.md](docs/evaluation.md).

## 🩺 Fault detection

A controller that copes with a fault also hides it. The detector compares each
component with its healthy behaviour: pump, dry cooler, chiller and the heat
path from servers to water. In simulation with sensor noise it found all 40
faulty runs, typically within one to two hours, with no false alarm on three
healthy days. A pump fault sometimes raises a second alarm.

![Deviation of each component with a fouled dry cooler](docs/results/fault_detection.png)

These numbers are optimistic compared with a real plant. Method and limits:
[docs/fault-detection.md](docs/fault-detection.md).

## 🚀 How to run

Developed with **MATLAB R2026b**. Required:

- MATLAB, Simulink
- Simscape, **Simscape Fluids**
- Model Predictive Control Toolbox (needs Control System Toolbox)
- Optimization Toolbox

Clone the repository, open its root folder in MATLAB, then:

```matlab
addpath MATLAB
run_project            % quick run, 3 to 6 minutes
```

The quick run prints a table with the baseline and PI on all five scenarios and
the MPC on the nominal day. Expected: `timeOutside_min` is 0 in every row, and
for the nominal day the cooling energy is about 300 kWh (baseline), 207 kWh (PI)
and 180 kWh (MPC).

| To do this | Run |
|---|---|
| Guided demo: three controllers and a hidden fault | open `MATLAB/coolingDemo.m` and run the sections |
| Fault detection study | `faultStudy` |
| Every result in `docs/results` (a few hours) | `run_project("full")` |
| Tests (17, a few minutes) | `runtests('tests')` |

## 🔧 MATLAB and Simulink use

| Part | Tools |
|---|---|
| Plant | Simulink, Simscape thermal liquid, Simscape Fluids pump, MATLAB Function blocks |
| Baseline and PI | Relay and Discrete PID Controller blocks |
| Prediction model | Gray-box fit with `lsqnonlin` |
| MPC | `nlmpc` and the Nonlinear MPC Controller block |
| Demo | Plain text Live Script |
| Automation and tests | Models built by script, `Simulink.SimulationInput`, `matlab.unittest` |

## 📂 Repository structure

```text
MATLAB/        run_project.m, coolingDemo.m and all functions, including model build scripts
Simulink/      dataCenterPlant, baselineControl, piControl, mpcControl
data/sample/   the five scenarios (CSV)
docs/          documentation; docs/results holds metrics and figures
tests/         unit tests
Images/        model diagrams
```

| Document | Content |
|---|---|
| [model.md](docs/model.md) | plant model and its checks |
| [baseline.md](docs/baseline.md) | thermostatic controller and tuning |
| [controllers.md](docs/controllers.md) | PI, prediction model and MPC |
| [evaluation.md](docs/evaluation.md) | comparison, envelope, carbon, sensitivity |
| [fault-detection.md](docs/fault-detection.md) | detecting degraded components |
| [scenarios.md](docs/scenarios.md) | scenarios, limits, metrics |
| [literature.md](docs/literature.md) | sources and assumptions |
| [next-steps.md](docs/next-steps.md) | open work and ideas |
| [requirements.md](docs/requirements.md) | competition rules, brief requirements and status |
| [video-script.md](docs/video-script.md) | draft narration for the video |

## ⚠️ Limits

Nothing here has been validated against a real data centre. Several equipment
sizes are assumptions, the load and weather are synthetic, and the controllers
were designed and checked on the same scenarios they are evaluated on.

## 🤖 Generative AI usage

Claude Code with the MATLAB MCP Server, under the direction of the team:

| Task | What the AI did |
|---|---|
| Requirements and research | read the competition rules and the brief, collected sources for parameter values |
| Modelling | wrote the scripts that build the Simulink models and the Simscape Fluids loop |
| Control | built and tuned the thermostat and PI, fitted the prediction model, built the MPC |
| Verification | wrote and ran the tests, sensitivity analysis and fault study in MATLAB |
| Documentation | wrote the documents, figures, demo and video script draft |

It also made mistakes that testing caught, among them a chiller below the legal
efficiency minimum and an MPC that overheated the servers when its model was
slightly wrong. [docs/genai-log.md](docs/genai-log.md) records each use, the
mistakes and their fixes, and whether a team member has reviewed it. Team review
is still in progress.

## 👥 Team

- JHONS JANNER SAMUEL .S
- Ezra
- Muhamad Al Fatih

## 📄 License

[MIT](LICENSE)

## 🏆 Links

[Competition](https://www.mathworks.com/academia/students/competitions/student-challenge/global-student-challenge.html) ·
[Challenge Project Hub](https://github.com/mathworks/MATLAB-Simulink-Challenge-Project-Hub) ·
[Discussion #196](https://github.com/mathworks/MATLAB-Simulink-Challenge-Project-Hub/discussions/27)
