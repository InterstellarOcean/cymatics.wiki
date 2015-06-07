# Parties
* *Event* - data structure describing the occurrence
* *Publisher* - events source component, there may be more that one
* *Subscriber* - events consumer component, there may be more that one
* *EventBus* - the component that *accepts* events from publishers and *notifies* event subscribers

### Discussion
EventBus decouples publishers and subscribers from each other. That includes also decoupling publishers and subscribers from themselves in their group.

# Use cases
1. EventBus *registers* all publishers on event types they produce
1. EventBus *subscribes* all subscribers on event types they support
1. Publisher *posts* the event on EventBus
1. EventBus *accepts* the event and *notifies* subscribers
1. All subscribed to the event subscribers are *notified* of the event

### Discussion
As publisher is an active party, it depends on EventBus as it uses it by posting events. For successful decoupling the EventBus should not depend on subscribers. That would make preferable that subscribers subscribes themselves to the EventBus. And that would make all parties independent of each other and dependent on single component, the EventBus.

However, it's easy and tempting to allow dependency injection technique to effectively find and 'subscribe' all qualifying subscribers.

In fact, the latter is the recommended approach: both publishers (sic!) and subscribers should be discovered and subscribed by the EventBus matching one to each other by event type.

**TODO**
* Above sounds like singleton EventBus is enough. To maximize decoupling use of multiple specialized EventBuses are preferred.
* Possibility of use many EventBuses subscribed to the same publisher, or event type. Problem of event processing ordering is shifted from publisher (publish to many EventBuses sequentially), and from subscriber (ordered collection of subscribers), and from roles mixing (subscribers that are also publishers), to EventBuses graphing: an event may be sent to many EventBuses and their subscribers sets, and order is fixed in EventBus level.
* Subscribing with functional approach to enable specific consumer method names and to enable multiple subscriptions for single subscriber (i.e. subscribing single EventBus for multiple event types).
* Posting to many EventBuses using functional approach. But beware of event duplication.
* Posting and notifying using functional approach to eliminate ordering problem.
