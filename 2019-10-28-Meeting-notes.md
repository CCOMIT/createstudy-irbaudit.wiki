Jimmy walked through the code that will be used to create studies in EPIC.  The process goes something like:

1. Studies are pulled from HawkIrbWebService
2. createstudy/irbaudit manipulates the data and builds an EPIC request
3. Request is pushed to EPIC API to add the studies to EPIC

* Jimmy said the requests pushed to EPIC are processed in their release server, which is not the same as their production server.