# Import Voluntary Disclosure Frontend

## Purpose
This is the frontend service for the Import Voluntary Disclosure service. It provides user screens to allow users

## Running the service
### Service manager
The whole service can be started with
sm --start IMPORT_VOLUNTARY_DISCLOSURE_FRONTEND -r
### Locally
sbt run or
sbt 'run 7951'

## Endpoints
The following endpoints are implemented:

   
* **GET         /eoriDetails**        
  endpoint for retrieving Known EORI Details (makes downstream call to MDG SUB09)

* **POST        /case**              
  endpoint for creating a new submission (make downstream call to EIS Create case)

* **POST        /update-case**              
  endpoint for creating a new submission (make downstream call to EIS Update case)
