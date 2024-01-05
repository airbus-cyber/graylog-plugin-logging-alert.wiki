# Navigating Graylog
## Web resources

To find all files which describe web resources do a search for `@Path` in `graylog2-server/src/main/java`:
```
grep -rn "@Path"
```
The extreme majority are REST resources.

# Architecture

# Classes
## org.graylog

### events
#### processor.EventProcessor
Parent interface of all classes which create events. Implemented by `org.graylog.events.processor.aggregation.AggregationEventProcessor` and `org.graylog.events.processor.systemnotification.SystemNotificationEventProcessor`.

#### notifications.EventNotificationContext

### scheduler.JobTriggerDto