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

### events.notifications.EventNotificationContext

### scheduler.JobTriggerDto