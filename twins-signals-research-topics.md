1. **Signal Timing as a “Programmable Material” (Green-Wave Physics + Compilation)**
- What mathematical analogies (wave propagation, coupled oscillators, PDE/graph signal processing) best predict when “compiled” green waves emerge vs break down under stochastic arrivals and turning flows?
- How can a digital twin translate (“compile”) high-level flow intentions (e.g., prioritize eastbound platoons, cap spillback probability) into controller parameters with formal guarantees and measurable real-world transfer?

2. **Self-Healing Intersections via Off-Manifold Detection and Safe Degraded Modes**
- How can a twin detect that an intersection is behaving off-manifold (sensor drift, cabinet faults, atypical queue signatures) using invariant features, and distinguish faults from genuine demand regime shifts?
- What degraded-mode policies (fixed-time fallback, conservative all-red extensions, protected-only turns) minimize safety risk while preserving recoverable capacity, and how can the twin re-identify parameters online to exit degraded mode safely?

3. **Counterfactual Smart Signals for Real-Time Causal Estimation (“What If Phase X Changed?”)**
- Which online causal inference approaches can estimate the instantaneous marginal effect of a signal action (phase split/offset change) in the presence of interference across intersections and adaptive behavior by drivers?
- How can a twin maintain calibrated counterfactual worlds without “double counting” feedback loops (re-routing, platoon reshaping) and provide uncertainty bounds tight enough to drive adaptive control decisions?

4. **Digital-Twin–Guided “Social Contracts” for Signals (Policy Constraints + Negotiated Tradeoffs)**
- How can civic rules (school-zone safety, hospital access, nighttime noise caps, transit reliability floors) be encoded as machine-checkable constraints and ethical objective functions that are auditable and contestable?
- What negotiation frameworks (multi-objective optimization with explicit trade spaces, participatory weights, constraint hierarchies) produce decisions that remain stable under political/value changes while avoiding hidden bias?

5. **Signals that Learn Local Driving Culture (Behavioral Calibration + Conflict Reduction)**
- Which measurable behavioral parameters (gap acceptance, compliance rates, start-up lost time, yielding norms) most influence safety-critical outcomes, and how can a twin identify them from partial observations?
- Can adaptive timing/clearances reduce severe conflicts without unduly suppressing capacity, and how do we prevent “learning culture” from codifying unsafe norms or discrimination?

6. **Imagination Engine for Rare Events (Synthetic Edge Cases for Robust Controllers)**
- What generative scenario methods (simulation-based adversarial search, diffusion models constrained by physics, causal generative models) produce rare-event distributions that are plausible and coverage-complete for signal control?
- How should robustness be evaluated: worst-case regret, conditional value-at-risk on spillback, safety-violation frequency, and transfer to real incidents not seen in training?

7. **“Ecological” Signals for Urban Wildlife and Soundscapes (Noise + Habitat in the Twin)**
- How can a twin couple traffic flow with noise propagation and habitat corridor models to quantify ecological impacts of signal timing at actionable temporal/spatial resolution?
- What control strategies reduce nighttime noise peaks or protect migration crossings while maintaining minimum mobility service levels, and how should tradeoffs be valued and governed?

8. **Intersection “Digital Twin Theatre” (Human-Selectable Futures + Uncertainty Bands)**
- What visualization paradigms best communicate multiple candidate timings as short “future previews” with uncertainty, enabling operators to choose safely under time pressure?
- How can the theatre avoid manipulation/automation bias while remaining faithful to model uncertainty and causal assumptions (e.g., counterfactual vs predictive views)?

9. **Signals as Market Mechanisms (Tokenized Right-of-Way + Priority Credits)**
- What market designs (credits, auctions, congestion pricing at phases) can allocate right-of-way among transit, freight, bikes, and emergency services while preserving hard safety constraints?
- How can a twin test incentive compatibility, equity impacts, and strategic manipulation (e.g., spoofed priority claims) and derive governance rules that prevent “mobility redlining”?

10. **Multi-Agent Negotiation at the Stop Line (Intent Publication + Minimal Signaling)**
- Under what adoption and communication assumptions can intent-sharing (V2X) reduce reliance on rigid phases, and what hybrid designs remain safe with mixed human/AV traffic?
- How can a twin arbitrate negotiation protocols (reservation, slotting, game-theoretic bargaining) to avoid deadlocks and ensure fairness, and what verification evidence is required before field trials?

11. **Latency-Aware Smart Signals (Provable Stability Under Jitter and Packet Loss)**
- How do communication delays and packet loss alter closed-loop stability for adaptive signals, and what control-theoretic conditions (input-to-state stability, small-gain bounds) can be enforced in practice?
- Can a twin co-design sensing, networking, and control (edge compute placement, sampling rates) to guarantee performance envelopes under worst-case jitter scenarios?

12. **Privacy-Preserving Twins for Smart-Signal Optimization (Federated/Secure Aggregation)**
- Which privacy-preserving learning schemes (federated learning, secure aggregation, differential privacy) can support signal optimization without raw trajectories, and what is the performance–privacy frontier?
- How do privacy mechanisms interact with bias and observability (e.g., underrepresented road users), and how can a twin detect when privacy noise causes unsafe or inequitable decisions?

13. **Adversarial Urbanism / Red-Team Signals (Robustness to Deception)**
- What deception strategies (phantom congestion via spoofed probes, manipulated detectors, coordinated slow-driving) are most effective at perturbing smart-signal control, and what early-warning signatures exist?
- How can a twin support red-team/blue-team evaluation with measurable robustness metrics (false positive/negative costs, safe fallback triggers) and produce controllers resilient to partial compromise?

14. **Cross-Domain Twins (Weather–Traffic–Power Coupling for Signal Decisions)**
- How should cross-domain models be coupled (traffic ↔ weather hazards ↔ grid load) to avoid compounding errors and produce decisions that remain safe under correlated shocks?
- Can signal policies reduce grid stress (e.g., smoothing stop-go near EV fast chargers) without creating traffic safety regressions, and what causal evidence supports these multi-domain objectives?

15. **Signals that Shape Demand in Real Time (Forecast + Incentive Coordination)**
- What mechanisms (green-wave routing suggestions, dynamic message signs, coordinated curb pricing) can be controlled indirectly by signals, and how can a twin estimate behavioral response without overfitting?
- How do we evaluate welfare impacts and fairness when shaping demand, and what constraints prevent “nudging” strategies from becoming coercive or discriminatory?

16. **Time-Dilation Twins (Faster-Than-Real-Time Micro-Forecasts + Receding-Horizon Search)**
- What compute/latency budgets allow a twin to run faster-than-real-time to evaluate many action sequences (like chess search) over a 2–5 minute horizon, and when does model error dominate the benefit?
- Which planning methods (MPC, Monte Carlo tree search, ensemble rollouts) yield robust, safe actions under uncertain demand and imperfect state estimation?

17. **Moral Injury / Safety-First Control (Ethical Objectives Beyond Throughput)**
- What ethical objective functions (minimize severe-conflict risk, protect vulnerable road users, reduce exposure) are defensible and operationalizable, and how do they compare to delay-based objectives in real deployments?
- How can a twin measure safety proxies (near-miss indicators, conflict metrics) reliably enough to drive control without creating unintended harm (risk displacement to side streets)?

18. **Cultural-Event-Aware Signals (Calendar/Social Sensing for Pre-Staging Control)**
- Which data sources (event calendars, ticketing, transit APC, social media signals) best predict crowd surges, and how can a twin fuse them while managing bias and privacy risk?
- How early should signals pre-stage pedestrian phases and transit priority to reduce dangerous crowding, and what rollback criteria prevent overreaction to false positives?

19. **Crowd + Pedestrian “Herd Dynamics” at Signals (Group Flows + Scrambles)**
- How can herd dynamics models (group flow, contagion-like crossing behavior) be integrated into a twin to predict compliance, spillover into roadways, and crossing safety?
- What adaptive strategies (scramble phases, dynamic walk intervals, curb management) best manage group flows, and how do they interact with vehicle progression and transit priority?

20. **Explainable Smart Signals (Decision Narratives + Public Audits)**
- What forms of “decision narratives” are both faithful and auditable (e.g., causal claims, uncertainty, constraint satisfaction proofs) and improve public acceptance?
- How can the twin generate explanations that withstand post-hoc audits, including traceability from data → model state → optimization → controller commands?

21. **Digital Twin as a Sandbox for New Signal Paradigms (Reservation/Phase-Free/Flashing)**
- What experimental protocols and safety cases are required to test unconventional paradigms (reservation-based intersections, phase-free control, dynamic right-of-way under flashing) in a twin before limited field trials?
- How do we define and validate “equivalence to safety” when moving away from conventional phasing, especially in mixed fleets with vulnerable road users?

22. **Urban Rhythm Synchronization (Coupled Oscillators: Transit, Schools, Shifts)**
- Can city rhythms be modeled as coupled oscillators and used to synchronize signals with transit headways, school release times, and shift changes to reduce systemic queuing?
- What identification and control methods maintain synchronization under drift (late buses, incident delays) without amplifying volatility or disadvantaging side streets?

23. **Equity Stress-Testing for Smart Signals (No-Harm Constraints + Worst-Case Groups)**
- How can a twin intentionally probe “who loses” under any optimization using distributionally robust optimization or worst-case subgroup constraints, rather than average metrics?
- What monitoring and rollback rules ensure no-harm guarantees remain valid over time as demand, enforcement, and neighborhood conditions change?

24. **Temporal “Shadow City” Twins (Running Alternate Laws of Time)**
- Can a twin maintain multiple parallel temporal models (weekday vs weekend, school-in vs school-out, summer vs winter) and switch controllers without inducing instability or unfair discontinuities?
- What change-detection and controller handoff mechanisms prevent “time-regime thrashing” when the city transitions between rhythms (e.g., sudden snow, unexpected closures)?

25. **Signals as Urban “Cinematography” (Staging Attention and Safety)**
- How can a twin model the perceptual field of road users (salience, attention limits, glare, signage clutter) so signal timing and indications reduce surprise and conflict, not just delay?
- What objective functions and validation protocols connect perceptual risk proxies (late braking, hesitation, red-light running likelihood) to controller decisions that are demonstrably safer?

26. **Micro-Climates at the Intersection (Fog, Heat, Ice Pockets + Adaptive Timing)**
- How can a cross-domain twin infer intersection-scale micro-climates (black ice near rivers, fog pockets, heat-induced equipment drift) from sparse sensors and incorporate them into safe signal timing and clearance choices?
- What policies best trade capacity for safety under localized hazards (longer all-red, extended walk, reduced permissive turns), and how do we prove they don’t create new network-level risks (spillback into high-speed approaches)?

27. **The “Narrative Budget” for Signals (Explainability Under Cognitive Load)**
- How can a twin generate explanations constrained by a strict “narrative budget” (e.g., 1 sentence, 10 seconds) that still preserve causal validity and uncertainty, for operators and the public?
- Which compression strategies (counterfactual snippets, constraint certificates, minimal causal graphs) maximize trust and auditability without hiding tradeoffs or inducing automation bias?
