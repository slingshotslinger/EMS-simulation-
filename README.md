🚑 EMS Simulation — Bengaluru Smart Emergency Response System
Bengaluru · Karnataka · 2026
A browser-based HTML5 simulation that automatically selects the optimal ambulance and hospital for emergency incidents across Bengaluru using multi-objective optimisation algorithms.

📌 Overview
Currently, only 34% of Bengaluru emergencies reach hospital within 60 minutes (the Golden Hour). This simulation addresses that by replacing manual dispatch with intelligent, algorithm-driven routing — achieving 78% Golden Hour compliance across 500 synthetic test incidents.

⚙️ How It Works
The system processes each emergency through 5 stages:

ISS Assessment — Calculates Injury Severity Score (Consciousness + Respiratory + Bleeding, 0–4 each). Adjusts for age and critical flags. Max ISS = 12.
Traffic & Blockages — Applies 7 time-band traffic multipliers (worst: Evening Rush ×2.8). Removes peak blockages from routing graph.
Dijkstra Routing — Finds shortest path through road graph for ambulance dispatch. Scales to multi-casualty events.
Hospital Scoring — Scores hospitals on availability, resources, travel time, and patient-type match.
Golden Hour Check — Validates total ETA against the 60-minute survival threshold.


🧠 Algorithms
AlgorithmUsed ForDescriptionDijkstraAll patientsShortest-path routing through Bengaluru road graphNSGA-IIP1 Critical (ISS ≥ 9)Non-dominated Sorting Genetic Algorithm II — Pareto optimisation across 3 objectives, 20 generationsMOPSOP2/P3 Stable (ISS < 9)Multi-Objective Particle Swarm Optimisation — 25 particles, 30 iterations
Objective Functions (all minimised simultaneously)

f1 = Travel Time
f2 = Resource Deficit (ambulance availability + blood/ICU)
f3 = Type Mismatch (trauma vs general hospital fit)


📊 Results
MetricValueGolden Hour Compliance78% (up from 34%)Avg ETA — P1 Critical23 minutesNSGA-II Hospital Match Accuracy94%MOPSO Hospital Match Accuracy89%

🗺️ Simulation Scope

7 ambulance bases
9 hospitals
10 zones
500 synthetic incidents
Real Bengaluru GPS coordinates


📁 Files
FileDescriptionERS_Final_v5.pptxFull academic presentation (13 slides)

👤 Author
slingshotslinger
Academic Project · 2026
