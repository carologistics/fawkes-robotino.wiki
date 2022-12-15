what we found or learned:  
There is action called _visit_.  
Actions we need or we can use are under _action-mapping_ in file _clips-executive.yaml_.

what we did:  
define object( stations in _visitall-domain.clp_)  
create goals, plans and plan actions( in _goal-reasoner.clp_ and fixed-sequence.clp)  

debug: comment this line( _goal-reasoner.clp_)  
_;(wm-fact (key navgraph waitzone generated) (value TRUE))_