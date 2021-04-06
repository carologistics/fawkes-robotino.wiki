Venue: Online

Date: Saturday, 31.10.2020 14:00

Participants: Daniel, Mostafa, Tarik, Till

Finalizing the agent:
* Default dropping products
  * dont drop workpieces that are worth keeping
  * bound to order and has ring on it
  * timeout if needed (not for now)
  * similar to expired product management
* Make payments with high priority (different goal tree branch) if payments are needed now
  * even higher than C0
* Priorities Orders
  * Focus on C2 and C3 in parallel
  * Priority of filling cap stations
* Storage Station
  * make PR for rule changes, ask for feedback, open voting
  * store a product if it is finished but cannot be delivered yet
    * always free cap station for if the station is needed (something waits at input)
      * either deliver to storage station
      * put in delivery station
      * wait (default if no other goal is formulated)
  * purchase the C0 (for order with quantity requested >1) from the storage station
    * don*t produce the second quantity by hand, instead use the purchase (if we want to deliver it)
* Fail simple goals if they stuck at selected (and no planner is busy atm)

Summary:
fix all issues labeled <agent> that do not have a <backlog> label
assign yourself for issues that you would like to address