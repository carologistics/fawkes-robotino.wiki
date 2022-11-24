### What we discovered so far regarding Task 1:

- Machine names and types are hard-coded into the domain (visitall-domain.clp).
- The relevant action is called "_visit [mps] [mps-side] [mps-team]_": To visit a machine add the respective action-plan to fixed-sequence.clp.
- Filter _debug11_ for "_action-name visit_" and "_(state _" or "_(state RUNNING)_" to verify whether the visit was executed. Furthermore delete first columns and then delete duplicates for better visibility.
- Loop over all known mps and add respective action-plan to fixed-sequence.clp using a state query. (Hint: It takes up to 40 seconds until all stations are visited)
- visit with multiple robots (distributed visits by simple modulo) in (visitall-domain.clp)


#### Next steps:


- optimize which robot visits which station

