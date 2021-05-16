Goal Selection of central goal tree:                                            
                                                                                
(In case of failure while the following steps are happening, abort all selection, reset to step 0)
                                                                                
Step 0: Robot waiting, "all" goals formulated (expect those that are currently >Selected) and not executable
Step 1: Executability of Leaf nodes                                       
Step 2: propagate Executability (adjust priorities)                             
Step 3: Root goal gets selected                                                 
Step 4: recursively select (but only among executable subgoals, also depends on compound goal type)
        outcome: one or more simple goals may be selected -> Dispatched)
Step 5: flush all executable flags, return inner nodes to Formulated    
                                                                                
case: inner node finished -> Finished Completed and never gets reset to formulated