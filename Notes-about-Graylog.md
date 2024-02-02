# Navigating Graylog
## Web resources

To find all files which describe web resources do a search for `@Path` in `graylog2-server/src/main/java`:
```
grep -rn "@Path"
```
The extreme majority are REST resources.

# Architecture

# Classes
* org
  * graylog
    * events
      * event.EventDto: data object which represents events
      * notifications.EventNotificationContext
      * processor.EventProcessor: Parent interface of all classes which create events. Implemented by `org.graylog.events.processor.aggregation.AggregationEventProcessor` and `org.graylog.events.processor.systemnotification.SystemNotificationEventProcessor`.
      * search.EventsSearchService
      * rest.EventsResource: API entry point for `/events/search` and `/events/{event_id}`
    * scheduler.JobTriggerDto
  * graylog2.database.PersistedServiceImpl: services which require persistence (in MongoDb) of the object they manage extend this service