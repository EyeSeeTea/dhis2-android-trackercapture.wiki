
# API benchmark
Here we will describe the API calls the app is doing against the server

# Index
<dl>
  <dt>Login</dt>
  <dd>1. User login call.

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#login)

  </dd>
  <dd>2. Pull

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#pull-metadata)

  </dd>
</dl>

<dl>
  <dt>Actions</dt>
  <dd>* Update Event

  [Link]( )

</dd>
  <dd>* Swipe down or Sync button on settings

  [Link]( )

</dd>
</dd>
  <dd>* Sync remotely remove events

  [Link]( )

</dd>
</dd>
  <dd>* Automatic sync repeteable (1 min, 15 min, 1 hour)

  [Link]( )

</dd>
</dd>
  <dd>* Post event clicking in the diskette.

  [Link]( )

</dd>
</dd>
  <dd>* Sync multiple events using swipe down.

  [Link]( )

</dd>
</dd>
  <dd>* Force close and open the app.

  [Link]( )

</dd>
</dl>



# Login:

https://play.dhis2.org/android-previous1/api/23/me/?fields=id,created,lastUpdated,name,displayName,firstName,surname,gender,birthday,introduction,education,employer,interests,jobTitle,languages,email,phoneNumber,teiSearchOrganisationUnits[id],organisationUnits[id]

# Pull metadata:

 https://play.dhis2.org/android-previous1/api/system/info/

 https://play.dhis2.org/android-previous1/api/me?fields=organisationUnits[id,displayName,programs[id]],userCredentials[userRoles[programs[id]]],teiSearchOrganisationUnits

---

For each programs

Program uid: q04UBOqq3rp

https://play.dhis2.org/android-previous1/api/programs/q04UBOqq3rp?fields=*,trackedEntity[*],programIndicators[*],programStages[*,!dataEntryForm,program[id],programIndicators[*],programStageSections[*,programStageDataElements[*,programStage[id],dataElement[*,id,attributeValues[*,attribute[*]],optionSet[id]]],programIndicators[*]],programStageDataElements[*,programStage[id],dataElement[*,optionSet[id]]]],programTrackedEntityAttributes[*,trackedEntityAttribute[*]],!organisationUnits

---

https://play.dhis2.org/android-previous1/api/optionSets?paging=false&fields=*,options[*]

https://play.dhis2.org/android-previous1/api/constants?paging=false&fields=[:all]

https://play.dhis2.org/android-previous1/api/programRules?paging=false&fields=[:all]

https://play.dhis2.org/android-previous1/api/programRuleVariables?paging=false&fields=[:all]

https://play.dhis2.org/android-previous1/api/programRuleActions?paging=false&fields=[:all]

https://play.dhis2.org/android-previous1/api/relationshipTypes?paging=false&fields=[:all]

---

For each trackedEntityAttribute with true generated field.:

Params:

trackedEntityAttribute uid : xs8A6tQJY0s

https://play.dhis2.org/android-previous1/api/trackedEntityAttributes/xs8A6tQJY0s/generateAndReserve?numberToReserve=100

---



# Actions

# Click on sync button

https://play.dhis2.org/android-previous1/api/system/info/

https://play.dhis2.org/android-previous1/api/me?fields=organisationUnits[id,displayName,programs[id]],userCredentials[userRoles[programs[id]]],teiSearchOrganisationUnits


for each program:

https://play.dhis2.org/android-previous1/api/programs/uy2gU8kT1jF?fields=*,trackedEntity[*],programIndicators[*],programStages[*,!dataEntryForm,program[id],programIndicators[*],programStageSections[*,programStageDataElements[*,programStage[id],dataElement[*,id,attributeValues[*,attribute[*]],optionSet[id]]],programIndicators[*]],programStageDataElements[*,programStage[id],dataElement[*,optionSet[id]]]],programTrackedEntityAttributes[*,trackedEntityAttribute[*]],!organisationUnits

https://play.dhis2.org/android-previous1/api/optionSets?paging=false&fields=*,options[*]

https://play.dhis2.org/android-previous1/api/constants?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-20T23:58:52.961Z

https://play.dhis2.org/android-previous1/api/programRules?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-20T23:58:52.961Z

https://play.dhis2.org/android-previous1/api/programRuleVariables?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-20T23:58:52.961Z

https://play.dhis2.org/android-previous1/api/programRuleActions?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-20T23:58:52.961Z

https://play.dhis2.org/android-previous1/api/relationshipTypes?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-20T23:58:52.961Z

https://play.dhis2.org/android-previous1/api/system/info/

# Automatic sync (every 1min, 15 min, 1 hour..)

 https://play.dhis2.org/android-previous1/api/system/info/

https://play.dhis2.org/android-previous1/api/me?fields=organisationUnits[id,displayName,programs[id]],userCredentials[userRoles[programs[id]]],teiSearchOrganisationUnits

for each program:

https://play.dhis2.org/android-previous1/api/programs/uy2gU8kT1jF?fields=*,trackedEntity[*],programIndicators[*],programStages[*,!dataEntryForm,program[id],programIndicators[*],programStageSections[*,programStageDataElements[*,programStage[id],dataElement[*,id,attributeValues[*,attribute[*]],optionSet[id]]],programIndicators[*]],programStageDataElements[*,programStage[id],dataElement[*,optionSet[id]]]],programTrackedEntityAttributes[*,trackedEntityAttribute[*]],!organisationUnits&filter=lastUpdated:gt:2017-07-21T00:22:15.130Z

 https://play.dhis2.org/android-previous1/api/optionSets?paging=false&fields=*,options[*]&filter=lastUpdated:gt:2017-07-21T00:22:15.130Z

https://play.dhis2.org/android-previous1/api/constants?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:22:15.130Z

https://play.dhis2.org/android-previous1/api/programRules?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:22:15.130Z

https://play.dhis2.org/android-previous1/api/programRuleVariables?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:22:15.130Z

https://play.dhis2.org/android-previous1/api/programRuleActions?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:22:15.130Z

https://play.dhis2.org/android-previous1/api/relationshipTypes?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:22:15.130Z

https://play.dhis2.org/android-previous1/api/system/info/


# Search TrackedEntityAttribute

Only one call.

 https://play.dhis2.org/android-previous1/api/trackedEntityInstances?skipPaging=true&ouMode=ACCESSIBLE&ou=DiszpKrYNg8&filter=w75KJ2mc4zz:LIKE:ina&filter=cejWyOfXge6:EQ:Male&program=IpHINAT79UW

You can add more filters, the format is:

filter=UID:EQ:VALUE&UID2:EQ:VALUE2

Or without filters:

https://play.dhis2.org/android-previous1/api/trackedEntityInstances?skipPaging=true&ouMode=ACCESSIBLE&ou=DiszpKrYNg8&program=IpHINAT79UW

# Pull TrackedEntityAttribute

https://play.dhis2.org/android-previous1/api/system/info/

 https://play.dhis2.org/android-previous1/api/trackedEntityInstances/PQfMcpmXeFE

https://play.dhis2.org/android-previous1/api/enrollments?skipPaging=true&ouMode=ACCESSIBLE&trackedEntityInstance=PQfMcpmXeFE&fields=[:all]

---

For each program:

https://play.dhis2.org/android-previous1/api/events?skipPaging=true&ouMode=ACCESSIBLE&program=IpHINAT79UW&programStatus=ACTIVE&trackedEntityInstance=PQfMcpmXeFE&fields=[:all]

---

https://play.dhis2.org/android-previous1/api/system/info/

https://play.dhis2.org/android-previous1/api/enrollments?skipPaging=true&ouMode=ACCESSIBLE&trackedEntityInstance=PQfMcpmXeFE&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:42:59.953Z

---

For each program:

https://play.dhis2.org/android-previous1/api/events?skipPaging=true&ouMode=ACCESSIBLE&program=IpHINAT79UW&programStatus=ACTIVE&trackedEntityInstance=PQfMcpmXeFE&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:42:59.953Z

---


# Pull multiple TrackedEntityAttributes in a single action.

https://play.dhis2.org/android-previous1/api/system/info/

https://play.dhis2.org/android-previous1/api/trackedEntityInstances/UtDZmrX5lSd

https://play.dhis2.org/android-previous1/api/enrollments?skipPaging=true&ouMode=ACCESSIBLE&trackedEntityInstance=UtDZmrX5lSd&fields=[:all]

https://play.dhis2.org/android-previous1/api/events?skipPaging=true&ouMode=ACCESSIBLE&program=IpHINAT79UW&programStatus=ACTIVE&trackedEntityInstance=UtDZmrX5lSd&fields=[:all]

https://play.dhis2.org/android-previous1/api/trackedEntityInstances/nRcbpL1q9KL

https://play.dhis2.org/android-previous1/api/enrollments?skipPaging=true&ouMode=ACCESSIBLE&trackedEntityInstance=nRcbpL1q9KL&fields=[:all]

https://play.dhis2.org/android-previous1/api/events?skipPaging=true&ouMode=ACCESSIBLE&program=IpHINAT79UW&programStatus=ACTIVE&trackedEntityInstance=nRcbpL1q9KL&fields=[:all]

https://play.dhis2.org/android-previous1/api/trackedEntityInstances/uhubxsfLanV

https://play.dhis2.org/android-previous1/api/enrollments?skipPaging=true&ouMode=ACCESSIBLE&trackedEntityInstance=uhubxsfLanV&fields=[:all]

https://play.dhis2.org/android-previous1/api/events?skipPaging=true&ouMode=ACCESSIBLE&program=IpHINAT79UW&programStatus=ACTIVE&trackedEntityInstance=uhubxsfLanV&fields=[:all]

https://play.dhis2.org/android-previous1/api/events?skipPaging=true&ouMode=ACCESSIBLE&program=IpHINAT79UW&programStatus=COMPLETED&trackedEntityInstance=uhubxsfLanV&fields=[:all]

https://play.dhis2.org/android-previous1/api/trackedEntityInstances/PQfMcpmXeFE

https://play.dhis2.org/android-previous1/api/enrollments?skipPaging=true&ouMode=ACCESSIBLE&trackedEntityInstance=PQfMcpmXeFE&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:45:40.599Z

https://play.dhis2.org/android-previous1/api/events?skipPaging=true&ouMode=ACCESSIBLE&program=IpHINAT79UW&programStatus=ACTIVE&trackedEntityInstance=PQfMcpmXeFE&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:45:40.599Z

https://play.dhis2.org/android-previous1/api/events?skipPaging=true&ouMode=ACCESSIBLE&program=ur1Edk5Oe2n&programStatus=ACTIVE&trackedEntityInstance=PQfMcpmXeFE&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:45:40.599Z


https://play.dhis2.org/android-previous1/api/system/info/

https://play.dhis2.org/android-previous1/api/enrollments?skipPaging=true&ouMode=ACCESSIBLE&trackedEntityInstance=UtDZmrX5lSd&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:51:44.113Z

https://play.dhis2.org/android-previous1/api/events?skipPaging=true&ouMode=ACCESSIBLE&program=IpHINAT79UW&programStatus=ACTIVE&trackedEntityInstance=UtDZmrX5lSd&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:51:44.113Z

https://play.dhis2.org/android-previous1/api/system/info/

https://play.dhis2.org/android-previous1/api/enrollments?skipPaging=true&ouMode=ACCESSIBLE&trackedEntityInstance=nRcbpL1q9KL&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:51:44.113Z

https://play.dhis2.org/android-previous1/api/events?skipPaging=true&ouMode=ACCESSIBLE&program=IpHINAT79UW&programStatus=ACTIVE&trackedEntityInstance=nRcbpL1q9KL&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:51:44.113Z

https://play.dhis2.org/android-previous1/api/system/info/

https://play.dhis2.org/android-previous1/api/enrollments?skipPaging=true&ouMode=ACCESSIBLE&trackedEntityInstance=uhubxsfLanV&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:51:44.113Z

https://play.dhis2.org/android-previous1/api/events?skipPaging=true&ouMode=ACCESSIBLE&program=IpHINAT79UW&programStatus=ACTIVE&trackedEntityInstance=uhubxsfLanV&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:51:44.113Z

https://play.dhis2.org/android-previous1/api/events?skipPaging=true&ouMode=ACCESSIBLE&program=IpHINAT79UW&programStatus=COMPLETED&trackedEntityInstance=uhubxsfLanV&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:51:44.113Z

https://play.dhis2.org/android-previous1/api/system/info/

https://play.dhis2.org/android-previous1/api/enrollments?skipPaging=true&ouMode=ACCESSIBLE&trackedEntityInstance=PQfMcpmXeFE&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:51:44.113Z

https://play.dhis2.org/android-previous1/api/events?skipPaging=true&ouMode=ACCESSIBLE&program=IpHINAT79UW&programStatus=ACTIVE&trackedEntityInstance=PQfMcpmXeFE&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:51:44.113Z

https://play.dhis2.org/android-previous1/api/events?skipPaging=true&ouMode=ACCESSIBLE&program=ur1Edk5Oe2n&programStatus=ACTIVE&trackedEntityInstance=PQfMcpmXeFE&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:51:44.113Z


# New trackedEntityInstance


Method Post

Url: https://play.dhis2.org/android-previous1/api/trackedEntityInstances/

Body:

```
{
	"attributes": [{
		"value": "mail@mail.com",
		"attribute": "NDXw0cluzSw"
	}, {
		"value": "",
		"attribute": "OvY4VVhSDeJ"
	}, {
		"value": "Dir",
		"attribute": "VqEFza8wbwA"
	}, {
		"value": "2017-07-21",
		"attribute": "iESIqZ0R0R0"
	}, {
		"value": "",
		"attribute": "lw1SqmMlnfh"
	}, {
		"value": "ina",
		"attribute": "w75KJ2mc4zz"
	}, {
		"value": "cc",
		"attribute": "zDhUuAYrxNC"
	}],
	"orgUnit": "DiszpKrYNg8",
	"relationships": [{
		"displayName": null,
		"relationship": "o51cUNONthg",
		"trackedEntityInstanceA": "DhNUYU7cUNG",
		"trackedEntityInstanceB": "PQfMcpmXeFE"
	}],
	"trackedEntity": "nEenWmSyUEp",
	"trackedEntityInstance": "DhNUYU7cUNG"
}
```

https://play.dhis2.org/android-previous1/api/trackedEntityInstances/DhNUYU7cUNG?fields=created,lastUpdated


---

Method: Post

Url: https://play.dhis2.org/android-previous1/api/enrollments/

Body:

```
{
	"attributes": [{
		"value": "ina",
		"attribute": "w75KJ2mc4zz"
	}, {
		"value": "cc",
		"attribute": "zDhUuAYrxNC"
	}, {
		"value": "mail@mail.com",
		"attribute": "NDXw0cluzSw"
	}, {
		"value": "2017-07-21",
		"attribute": "iESIqZ0R0R0"
	}, {
		"value": "Dir",
		"attribute": "VqEFza8wbwA"
	}],
	"enrollment": "d7aXM2u7CjN",
	"enrollmentDate": "2017-07-20T01:00:00.000Z",
	"followup": false,
	"incidentDate": "2017-07-21T01:00:00.000Z",
	"orgUnit": "DiszpKrYNg8",
	"program": "uy2gU8kT1jF",
	"status": "ACTIVE",
	"trackedEntityInstance": "DhNUYU7cUNG"
}
```

---

https://play.dhis2.org/android-previous1/api/enrollments/d7aXM2u7CjN?fields=created,lastUpdated


For each event (the next two calls):

---

Method Post

Url: https://play.dhis2.org/android-previous1/api/events/

Body:

```
{
	"dataValues": [{
		"value": "23",
		"dataElement": "UXz7xuGCEhU",
		"providedElsewhere": false,
		"storedBy": "android"
	}, {
		"value": "Red",
		"dataElement": "utliJZmDeeC",
		"providedElsewhere": false,
		"storedBy": "android"
	}],
	"dueDate": "2017-07-20T01:00:00.000Z",
	"enrollment": "d7aXM2u7CjN",
	"event": "CEqJFjZsTH5",
	"eventDate": "2017-07-21",
	"orgUnit": "DiszpKrYNg8",
	"program": "uy2gU8kT1jF",
	"programStage": "eaDHS084uMp",
	"status": "SCHEDULE",
	"trackedEntityInstance": "DhNUYU7cUNG",
	"coordinate": {
		"latitude": null,
		"longitude": null
	}
}
```

---

https://play.dhis2.org/android-previous1/api/events/CEqJFjZsTH5?fields=created,lastUpdated

---

