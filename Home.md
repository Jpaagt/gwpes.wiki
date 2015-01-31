# Generic Web Push Event System
System that collects events from other systems and pushes them to subscribed web based clients.

## Architecture

### Technology stack

* Web Push solution. Alternatives
** Cometd
* Event management system supporting incoming event queues and topic based distribution of events
** Option to handle different QoS for events
*** Persistent vs Non-Persistent Messaging
*** Ordering of messages
** Pluggable event consumers:
*** Based on JMS queues
*** Other push technologies
*** DB Polling
* Generic event structure representation model
* Javascript client API to subscribe to event topics