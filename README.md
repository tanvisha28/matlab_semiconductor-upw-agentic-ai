
## Project title
Agentic AI for Semiconductor Fab Water Quality, Contamination Prevention and Resource Optimization

## Project objective
Develop a MATLAB- and Simulink-based decision-support prototype that monitors a simulated semiconductor ultrapure water treatment system, detects abnormal water-quality and equipment conditions, investigates possible causes through AI agents, simulates alternative operating scenarios, and recommends engineering actions.

## Day 1 — Engineering foundation and data generation

### Learning
- Semiconductor fabrication and wafer cleaning.
- Ultrapure water treatment.
- Reverse osmosis and membrane fouling.
- Deionization and polishing.
- Conductivity and resistivity.
- TOC, turbidity, pressure and flow.
- Water recovery and energy consumption.

### Implementation
- Check MATLAB and Simulink installations.
- Check installed products and toolboxes.
- Download the UCI Water Treatment Plant dataset.
- Request SWaT dataset access.
- Define synthetic UPW sensor variables and units.
- Generate normal operating data.
- Generate at least five abnormal operating scenarios.
- Save data in CSV format.
- Preprocess and visualize the data.
- Document assumptions and event labels.

### Day 1 deliverables
- Synthetic UPW dataset.
- Data dictionary.
- Engineering assumptions document.
- Sensor trend plots.
- Normal and abnormal scenario comparisons.

## Day 2 — Machine learning and digital twin

### Learning
- Time-series data analysis.
- Statistical features and moving averages.
- Anomaly detection.
- Classification and regression.
- Train/test splitting and data leakage.
- Precision, recall, F1, MAE and RMSE.
- Simulink block diagrams.
- Basic process modeling and simulation.

### Implementation
- Implement Isolation Forest anomaly detection.
- Train Random Forest regression for membrane performance.
- Evaluate models using chronological data splits.
- Investigate false alarms.
- Build a simplified RO treatment model in Simulink.
- Simulate normal and fouling conditions.
- Calculate water recovery.
- Calculate specific energy consumption.
- Connect MATLAB prediction results with simulation functions.

### Day 2 deliverables
- Trained ML models.
- Model evaluation report.
- Simulink process model.
- Simulation comparison plots.
- Water recovery and energy calculations.

## Day 3 — Agentic AI and final application

### Learning
- Large language models.
- AI agents and orchestration.
- Tool calling.
- Model Context Protocol.
- MATLAB MCP Server.
- MATLAB Agentic Toolkit.
- Human-in-the-loop validation.

### Implementation
- Configure MATLAB MCP Server and Agentic Toolkit.
- Connect a supported external AI coding agent.
- Expose approved MATLAB analysis functions.
- Implement an orchestrator.
- Implement an investigation agent.
- Implement an optimization agent.
- Enable agents to request MATLAB analysis and simulations.
- Generate evidence-backed engineering recommendations.
- Build a MATLAB dashboard.
- Test normal and abnormal scenarios.
- Prepare technical documentation and presentation.

### Day 3 deliverables
- Working agentic workflow.
- MATLAB tool functions.
- Investigation report.
- Optimization comparison.
- Interactive dashboard.
- Final source code.
- Technical report and presentation.

## Required final deliverables
1. Synthetic semiconductor UPW dataset.
2. Data dictionary and assumptions.
3. MATLAB source code.
4. Machine learning models.
5. Simulink process model.
6. MATLAB MCP integration.
7. Investigation and optimization agents.
8. Interactive dashboard.
9. Test results.
10. Project architecture documentation.
11. Final project presentation.

## Completion criteria
- Sensor data can be generated and loaded.
- Abnormal conditions can be detected.
- Model predictions can be evaluated.
- Simulink can simulate treatment behavior.
- AI agents can call approved MATLAB functions.
- An abnormal event can be investigated.
- Alternative scenarios can be compared.
- Recommendations include numerical evidence.
- The complete workflow can be demonstrated reproducibly.

## Scope and limitations
This is a three-day research and portfolio prototype, not a validated semiconductor fab control system. Synthetic measurements must be labeled as simulated. Industrial operating limits must be obtained from appropriate engineering references or facility specifications. Actual equipment control and automatic chemical or water-system adjustments are outside the project scope.
