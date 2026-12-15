# Improve Test Execution Performance Safely

Analyse my automation execution process and identify:
- Slow tests and repeated setup.
- Unnecessary waits or polling.
- Expensive test data creation.
- Browser / client initialization overhead.
- Resource leaks.
- Opportunities for parallel execution.
- Shared-state and environment bottlenecks.

Recommend optimizations that preserve reliability and test independence. Explain how to measure before and after. Do not trade away assertions or stability merely to make tests faster.

Base recommendations on available timing and project evidence; mark estimates and assumptions. Identify the target environment before proposing load or stress checks, and do not run them against a live system without explicit authorization.
