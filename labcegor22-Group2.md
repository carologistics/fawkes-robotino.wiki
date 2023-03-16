[[(group 2 doc)|labcegor22-Group2-doc]]
# something useful  
## git 
git add .  
git commit -m "sth"  
git push  
git branch -b newbanch  

## vscode fold all:  
strg(ctrl) + k + 0  

## vim find something:   
/ + "something you wanted": vim will highlight the matching content.  
for example:  
/goal-c0


# Task 1
what we found or learned:  
There is action called _visit_.  
Actions we need or we can use are under _action-mapping_ in file _clips-executive.yaml_.

## what we did:  
define object( stations in _visitall-domain.clp_)  
create goals, plans and plan actions( in _goal-reasoner.clp_ and fixed-sequence.clp)  

## debug: comment this line( _goal-reasoner.clp_)  
_;(wm-fact (key navgraph waitzone generated) (value TRUE))_  

# Task 2  
Pipeline:  
1. Base Station prepare to provide base
2. Robot retrieves base  
3. Ring Station prepare ring before base arriving  
4. Ring Station mount the ring upon the base
5. robote retrieves the WP(workpiece)
6. repeat 4. and 5. until a wished product of the order is done
7. Deliver station prepare the slide
8. robot deliver the product to DS  

The action: (`fawkes-robotino/cfg/conf.d/clips-executive.yaml` from line 121)  
1. prepare (station)   
2. retrieves (robot
3. deliver (robot) : wp-put-slide-cc, wp-get-shelf
4. mount (station) 
5. move (robot) : move

todo:  
While creating the goaltree, use salience to control the priority or create the subgoals simultaneously.  
define the wp during the program, assert(...)  
why should an additional base be paid for a ring?  
We might use RUN-ENDLESS type goal to realize the task-selection loop. 

## 16,03 notes
parent goal always in mode selected 
we write expander for it.

c0 runs to end.
gave the branch to Tarik

endless to make program running for the game, take orde handle order, for now just c0.

