Attendees: Sonja Daniel Matteo Tarik

Agenda:
Refactor agent goal tree towards an explicit long-term production strategy in favor of the current incremental approach

1. How should the goal tree(s) look?
   * one shared goal tree (how to handle failure propagation, localaly or shared?)
   * goal tree layout respects partial order of production steps (how deep should such a tree be?)
   * how to populate the tree?
     * inner nodes as usual (e.g., run-parallel)
     * leaf goals:
       * goal templates in the tree instead of simple goals
       * old "goal formulation" creates instances for those templates that get hooked at the places, where the corresponding templates are
     * move processing goals for mps to the production goal tree
       * make it executable in parallel to the transport goals
       * e.g., have resource locks for agent, processing goals do not require such a resource lock
       * only execute one transport goal at once per robot
2. How to add strategic prioritization?
   * Dynamically adjust the priority of each order depending on its progress, yield etc
3. How to handle with multiple agents interfering with a goal tree?
   * agent computes the impact of failure, adjusts tree which then is synced
4. When to start an order?
   * start all and let priorities decide?
   * make some logic for explicitly deciding which order to produce?
5. How are cross-order resources handled (caps, slide payments)?
   * not bound to the sub-tree, might be stolen (but the resource is reacquired with high priority at least)
   * how to update the tree accordingly? Should be similar to goal failure handling
6. Storage station?