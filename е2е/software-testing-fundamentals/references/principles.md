# 2. Main testing principles

Use these as decision rules, not slogans.

1. **Testing shows presence of defects, not their absence**  
   Passing tests reduce risk; they do not prove the product is correct everywhere.

2. **Exhaustive testing is impossible**  
   Prioritize by risk, criticality, and change impact. Use design techniques to sample inputs.

3. **Early testing saves time and money**  
   Review requirements and designs; push checks left (unit/integration before late system-only testing).

4. **Defects cluster together**  
   Focus deeper testing on historically buggy or complex modules.

5. **Pesticide paradox**  
   Repeating the same tests eventually finds fewer new defects. Refresh cases, data, and techniques.

6. **Testing is context-dependent**  
   Approach for safety-critical, embedded, web, and internal CRUD systems differs.

7. **Absence-of-errors fallacy**  
   A product with few defects can still fail users if it does not meet needs (validation matters).

## Agent rules

- When the user asks for “full coverage of all combinations”, cite principle 2 and propose risk-based sampling.
- When tests are always green but users complain, cite principles 1 and 7.
- When a suite is old and finds nothing, cite principle 5 and suggest redesign.
