This project includes a servers side that communicates with the DHIS2 instance.

The source file [server/api/dhis.js](https://github.com/broadinstitute/sabeti-dhis2-clinical-express/blob/master/server/api/dhis.js) contains the calls to the required DHIS2 endpoints.

On the other hand, [app/Data.js](https://github.com/broadinstitute/sabeti-dhis2-clinical-express/blob/master/app/Data.js), is similar to [data.js](https://github.com/broadinstitute/sabeti-dhis2-clinical/blob/master/src/data.js) in the local version of the dashboard tool, but instead of reading the data from a local csv, there are calls to the internal API of the app:

```axios.get(`http://localhost:3000/api/dhis`)```

In fact, if the URL above is loaded from the browser, one can see the response (assuming that the credential and event ID are all correct).
