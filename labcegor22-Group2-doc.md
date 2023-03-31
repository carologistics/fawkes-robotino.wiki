# goal tree


# goal creation
first try, expand parent into several subgoals
  but (sync) problem, parentgoal complete before subgoals hooking


# expand
condition checking in expander or selector

```mermaid
  graph TD;
      C0-ORDER-->BASE-CAP-READY;
      C0-ORDER-->MOUNT-CAP-THEN-GET-WP-GOAL;
      C0-ORDER-->INSTRUCT-DS-DELIVER;
      
      BASE-CAP-READY-->BUFFER-CAP-DISCARD-GOAL;
      BASE-CAP-READY-->PRE-GET-BASE-GOAL;

      MOUNT-CAP-THEN-GET-WP-GOAL-->MOUNT-CAP-GOAL;
      MOUNT-CAP-THEN-GET-WP-GOAL-->GET-MOUNTED-BASE-GOAL;

      BUFFER-CAP-DISCARD-GOAL-->BUFFER-CAP-GOAL;
      BUFFER-CAP-DISCARD-GOAL-->DISCARD-GOAL;
```

# Remaining Work   
Robot could be assign dynamiclly
