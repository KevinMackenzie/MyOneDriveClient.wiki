The backend will use a web API to communicate with the front-end in Electron.  Here is the work-in-progress description of these interfaces.
# General Info
Typical HTTP status codes will be returned in their associated situations.  For example, a request to get the status of a request that does not exist, or to submit a conflict resolution to a conflict that does not exist will return NOT FOUND.
# Task Statuses
## Request Queue
Enumerates the current request queue for local/remote requests.
## Request Status
This includes two different pieces of information.  If the request is a long-running request (i.e. download/upload), then this will return the progress.  It will also return conflict information, so if there is any intervention required for a task to be completed, this will reflect that; other statuses may include `in-progress`, `pending`, `canceled`, `completed`.
# Conflict Resolution
When a request status reflects that there is user action required, then this is the part of the API that the client uses to submit the user's decision (or submit a decision automatically).  The type of message sent will vary based on the conflict type, but an example would be: `{ "resolution": "keepBoth" }`.  The response to this request will either be ACCEPTED, or BAD REQUEST.  Conflicts will be indexed by a conflict ID that will be a part of the `Request Status`.
# Setting Which Files To Sync
There will be a route that allows the consumer to add/remove/view blacklist locations.  Accompanying this route will be another that allows the consumer to check if a given path is blacklisted under the current rule set.  There will also be an option to have regex expressions to determine if files are synced.