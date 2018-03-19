# API benchmark
[Move to benchmark](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#api-benchmark-1)

# Diagrams

[Drive folder](https://drive.google.com/open?id=1Df5WbL4py41LzaTNk8sARfTyXaJrJE2k)


[Move to diagrams](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#program-rule-fragment-workflow-diagrams)

# Program rule fragment workflow diagrams

<dl>
  <dt>Thread</dt>
  <dd>1. Common thread (Except ProgramOverviewFragment)

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#thread)

  </dd>
</dl>

<dl>
  <dt>Enrollment</dt>
  <dd>1. EnrollmentDataEntryFragment workflow

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#enrollment)

  </dd>
  <dd>2. EnrollmentDataEntryFragment actions

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#enrollment-actions)

  </dd>
</dl>
<dl>
  <dt>Program</dt>
  <dd>1. ProgramOverviewFragment workflow

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#program)

  </dd>
  <dd>2. ProgramOverviewFragment actions

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#program-actions)

  </dd>
</dl>

<dl>
  <dt>Event</dt>
  <dd>1. EventDataEntryFragment workflow

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#event)

  </dd>
  <dd>2. EventDataEntryFragment actions

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#event-actions)

  </dd>
</dl>
<dl>
  <dt>TrackedEntityInstanceProfile</dt>
  <dd>1. TrackedEntityInstanceProfileFragment workflow

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#trackedentityinstanceprofile)

  </dd>
  <dd>2. TrackedEntityInstanceProfileFragment actions

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#trackedentityinstanceprofile-actions)

  </dd>
</dl>
<dl>
  <dt>TrackedEntityInstanceDataEntryFragment</dt>
  <dd>1. TrackedEntityInstanceDataEntryFragment workflow

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#trackedentityinstancedataentry)

  </dd>
  <dd>2. TrackedEntityInstanceDataEntryFragment actions

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#trackedentityinstancedataentry-actions)

  </dd>
</dl>

# Thread

![](https://user-images.githubusercontent.com/5302538/33226387-9d3d04f2-d18c-11e7-8de8-ac6215d8c7ec.png)

# Enrollment

![](https://user-images.githubusercontent.com/5302538/33226362-5e37d55c-d18c-11e7-9a42-683bb9f7970b.png)

# Enrollment actions

![](https://user-images.githubusercontent.com/5302538/33226377-7b8772de-d18c-11e7-999c-52adc7a43be5.png)

# Program

![](https://user-images.githubusercontent.com/5302538/33226382-8b5ac53a-d18c-11e7-9cc8-972c11730c08.png)

# Program actions

![](https://user-images.githubusercontent.com/5302538/33226383-906c4602-d18c-11e7-8998-2f84303b9506.png)

# Event

![](https://user-images.githubusercontent.com/5302538/33226364-611e7d52-d18c-11e7-9f8f-88fe13925ebd.png)

# Event actions

![](https://user-images.githubusercontent.com/5302538/33226502-a13d5a4a-d18f-11e7-8e0c-e7fcf3a674bd.png)

# TrackedEntityInstanceProfile

![](https://user-images.githubusercontent.com/5302538/33226368-6750e5ca-d18c-11e7-8597-cf5ea71751fe.png)

# TrackedEntityInstanceProfile actions

![](https://user-images.githubusercontent.com/5302538/33226373-71aa8396-d18c-11e7-9512-5851121e62e4.png)

# TrackedEntityInstanceDataEntry

![](https://user-images.githubusercontent.com/5302538/33226367-650f59e0-d18c-11e7-9d81-12eabe70cc88.png)

# TrackedEntityInstanceDataEntry actions

![](https://user-images.githubusercontent.com/5302538/33226375-77049958-d18c-11e7-94a6-f036b491ed4e.png)

# API benchmark

Here we will describe the API calls the app is doing against the server

# Index
<dl>
  <dt>Login</dt>
  <dd>1. User login call.

  Blocking level: Priority Low, but user is totally blocked as expected, Fast.

  The user needs the server response to login again if the credentials was wrong, or to continue with the next 
  step(pull) before use the app.


  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#login)

  </dd>
  <dd>2. Pull

  Blocking level: Priority Low but user is blocked as expected, Slowest.
  If pull fail the user is moved to loginactivity.

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#pull-metadata)

  </dd>
</dl>

<dl>
  <dt>Actions</dt>
  <dd>* Click on sync button


  Blocking level: None. The user can use the app.

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#click-on-sync-button)

</dd>
  <dd>* Automatic sync (every 1min, 15 min, 1 hour..)

  Blocking level: None. The user can use the app.

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#click-on-sync-button)

</dd> 
  <dd>* Search TrackedEntityAttribute from search fragment

  Blocking level: None. The user can use the app 100% if is searching teis in the search fragment.

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#search-trackedentityattribute)

</dd> 

  <dd>* Search TrackedEntityAttribute from new relation dialog

  Blocking level: Medium. Progressbar is shown. The user need wait.

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#search-trackedentityattribute-from-dialog)

</dd> 

  <dd>* Pull TrackedEntityAttribute

  Blocking level: None. The user can use the app.

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#pull-trackedentityattribute)

</dd> 
  <dd>* Pull multiple TrackedEntityAttributes in a single action.

  Blocking level: None. The user can use the app.

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#pull-multiple-trackedentityattributes-in-a-single-action)

</dd> 
  <dd>* New trackedEntityInstance
  
  Blocking level: None. The user can use the app.

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#new-trackedentityinstance)

</dd> 
  <dd>* Update enrollment

  Blocking level: None. The user can use the app.

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#update-enrollment)

</dd> 
  <dd>* Update tracked entity attribute (swipe down)

  Blocking level: None. The user can use the app.

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#update-tracked-entity-attribute-swipe-down)

</dd> 
  <dd>* Update event

  Blocking level: None. The user can use the app.

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#update-event)

</dd>
  <dd>* sync a trackedentity with some enrollments and events

  Blocking level: None. The user can use the app.

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#sync-a-trackedentity-with-some-enrollments-and-events)

</dd>
  <dd>* Sync after create multiples Tei

  Blocking level: None. The user can use the app.

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#sync-after-create-multiples-tei)

</dd>
  <dd>* Sync Tracked entity instance

  Blocking level: None. The user can use the app.

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#sync-tracked-entity-instance)

</dd>
</dl>

# Login:

https://play.dhis2.org/android-previous1/api/23/me/?fields=id,created,lastUpdated,name,displayName,firstName,surname,gender,birthday,introduction,education,employer,interests,jobTitle,languages,email,phoneNumber,teiSearchOrganisationUnits[id],organisationUnits[id]

# Pull metadata:

 https://play.dhis2.org/android-previous1/api/system/info/

 https://play.dhis2.org/android-previous1/api/me?fields=organisationUnits[id,displayName,programs[id]],userCredentials[userRoles[programs[id]]],teiSearchOrganisationUnits

---

For each programs

Example Program uid: q04UBOqq3rp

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

Example trackedEntityAttribute uid : xs8A6tQJY0s

https://play.dhis2.org/android-previous1/api/trackedEntityAttributes/xs8A6tQJY0s/generateAndReserve?numberToReserve=100

---



# Actions

# Click on sync button

https://play.dhis2.org/android-previous1/api/system/info/

https://play.dhis2.org/android-previous1/api/me?fields=organisationUnits[id,displayName,programs[id]],userCredentials[userRoles[programs[id]]],teiSearchOrganisationUnits


for each program:

Example program uid: uy2gU8kT1jF

https://play.dhis2.org/android-previous1/api/programs/uy2gU8kT1jF?fields=*,trackedEntity[*],programIndicators[*],programStages[*,!dataEntryForm,program[id],programIndicators[*],programStageSections[*,programStageDataElements[*,programStage[id],dataElement[*,id,attributeValues[*,attribute[*]],optionSet[id]]],programIndicators[*]],programStageDataElements[*,programStage[id],dataElement[*,optionSet[id]]]],programTrackedEntityAttributes[*,trackedEntityAttribute[*]],!organisationUnits

https://play.dhis2.org/android-previous1/api/optionSets?paging=false&fields=*,options[*]

Example last updated local date: 2017-07-20T23:58:52.961Z

https://play.dhis2.org/android-previous1/api/constants?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-20T23:58:52.961Z

https://play.dhis2.org/android-previous1/api/programRules?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-20T23:58:52.961Z

https://play.dhis2.org/android-previous1/api/programRuleVariables?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-20T23:58:52.961Z

https://play.dhis2.org/android-previous1/api/programRuleActions?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-20T23:58:52.961Z

https://play.dhis2.org/android-previous1/api/relationshipTypes?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-20T23:58:52.961Z

https://play.dhis2.org/android-previous1/api/system/info/

continue with the tracked entity instance sync. [here](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#tracked-entity-instance-sync)


# Automatic sync (every 1min, 15 min, 1 hour..)

 https://play.dhis2.org/android-previous1/api/system/info/

https://play.dhis2.org/android-previous1/api/me?fields=organisationUnits[id,displayName,programs[id]],userCredentials[userRoles[programs[id]]],teiSearchOrganisationUnits

for each program:

Example programs uid: uy2gU8kT1jF

Example last updated local date: 2017-07-21T00:22:15.130Z

https://play.dhis2.org/android-previous1/api/programs/uy2gU8kT1jF?fields=*,trackedEntity[*],programIndicators[*],programStages[*,!dataEntryForm,program[id],programIndicators[*],programStageSections[*,programStageDataElements[*,programStage[id],dataElement[*,id,attributeValues[*,attribute[*]],optionSet[id]]],programIndicators[*]],programStageDataElements[*,programStage[id],dataElement[*,optionSet[id]]]],programTrackedEntityAttributes[*,trackedEntityAttribute[*]],!organisationUnits&filter=lastUpdated:gt:2017-07-21T00:22:15.130Z

 https://play.dhis2.org/android-previous1/api/optionSets?paging=false&fields=*,options[*]&filter=lastUpdated:gt:2017-07-21T00:22:15.130Z

https://play.dhis2.org/android-previous1/api/constants?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:22:15.130Z

https://play.dhis2.org/android-previous1/api/programRules?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:22:15.130Z

https://play.dhis2.org/android-previous1/api/programRuleVariables?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:22:15.130Z

https://play.dhis2.org/android-previous1/api/programRuleActions?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:22:15.130Z

https://play.dhis2.org/android-previous1/api/relationshipTypes?paging=false&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:22:15.130Z

https://play.dhis2.org/android-previous1/api/system/info/

continue with the tracked entity instance sync. [here](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#tracked-entity-instance-sync)

# Search TrackedEntityAttribute

Only one call filtered by program, organisation unit, and attributevalues:

Example organisation unit uid: DiszpKrYNg8

Example program uid: IpHINAT79UW

Example filters: dataelement cejWyOfXge6 value Male

 https://play.dhis2.org/android-previous1/api/trackedEntityInstances?skipPaging=true&ouMode=ACCESSIBLE&ou=DiszpKrYNg8&filter=w75KJ2mc4zz:LIKE:ina&filter=cejWyOfXge6:EQ:Male&program=IpHINAT79UW

You can add more filters, the format is:

filter=UID:EQ:VALUE&UID2:EQ:VALUE2

Or without filters:

https://play.dhis2.org/android-previous1/api/trackedEntityInstances?skipPaging=true&ouMode=ACCESSIBLE&ou=DiszpKrYNg8&program=IpHINAT79UW

# Search TrackedEntityAttribute from dialog

For each tracked entity attribute, and tei enrollment, and enrollment event:

 HTTP GET https://play.dhis2.org/android-previous2/api/system/info/
 HTTP GET https://play.dhis2.org/android-previous2/api/trackedEntityInstances/FcA5liuWG0x
 HTTP GET https://play.dhis2.org/android-previous2/api/enrollments?skipPaging=true&ouMode=ACCESSIBLE&trackedEntityInstance=FcA5liuWG0x&fields=%5B%3Aall%5D
 HTTP GET https://play.dhis2.org/android-previous2/api/events?skipPaging=true&ouMode=ACCESSIBLE&program=IpHINAT79UW&programStatus=ACTIVE&trackedEntityInstance=FcA5liuWG0x&fields=%5B%3Aall%5D
 HTTP GET https://play.dhis2.org/android-previous2/api/system/info/
 HTTP GET https://play.dhis2.org/android-previous2/api/enrollments?skipPaging=true&ouMode=ACCESSIBLE&trackedEntityInstance=FcA5liuWG0x&filter=lastUpdated%3Agt%3A2018-03-19T18%3A53%3A12.266Z&fields=%5B%3Aall%5D
 HTTP GET https://play.dhis2.org/android-previous2/api/events?skipPaging=true&ouMode=ACCESSIBLE&program=IpHINAT79UW&programStatus=ACTIVE&trackedEntityInstance=FcA5liuWG0x&filter=lastUpdated%3Agt%3A2018-03-19T18%3A53%3A12.266Z&fields=%5B%3Aall%5D

# Pull TrackedEntityAttribute

https://play.dhis2.org/android-previous1/api/system/info/

Example trackedEntityInstance uid: PQfMcpmXeFE

 https://play.dhis2.org/android-previous1/api/trackedEntityInstances/PQfMcpmXeFE

Example trackedEntityInstance uid: PQfMcpmXeFE

https://play.dhis2.org/android-previous1/api/enrollments?skipPaging=true&ouMode=ACCESSIBLE&trackedEntityInstance=PQfMcpmXeFE&fields=[:all]

---

For each program:

Example trackedEntityInstance uid: PQfMcpmXeFE

Example program uid: IpHINAT79UW

https://play.dhis2.org/android-previous1/api/events?skipPaging=true&ouMode=ACCESSIBLE&program=IpHINAT79UW&programStatus=ACTIVE&trackedEntityInstance=PQfMcpmXeFE&fields=[:all]

---

https://play.dhis2.org/android-previous1/api/system/info/

Example trackedEntityInstance uid: PQfMcpmXeFE

Example last updated local date: 2017-07-21T00:42:59.953Z

https://play.dhis2.org/android-previous1/api/enrollments?skipPaging=true&ouMode=ACCESSIBLE&trackedEntityInstance=PQfMcpmXeFE&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:42:59.953Z

---

For each program:

Example program uid: IpHINAT79UW

Example trackedEntityInstance uid: PQfMcpmXeFE

Example last updated local date: 2017-07-21T00:42:59.953Z


https://play.dhis2.org/android-previous1/api/events?skipPaging=true&ouMode=ACCESSIBLE&program=IpHINAT79UW&programStatus=ACTIVE&trackedEntityInstance=PQfMcpmXeFE&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:42:59.953Z

---


# Pull multiple TrackedEntityAttributes in a single action.

https://play.dhis2.org/android-previous1/api/system/info/

---

for each trackedEntityInstance:

Example trackedEntityInstance uid: UtDZmrX5lSd

https://play.dhis2.org/android-previous1/api/trackedEntityInstances/UtDZmrX5lSd

https://play.dhis2.org/android-previous1/api/enrollments?skipPaging=true&ouMode=ACCESSIBLE&trackedEntityInstance=PQfMcpmXeFE&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:45:40.599Z

https://play.dhis2.org/android-previous1/api/events?skipPaging=true&ouMode=ACCESSIBLE&program=IpHINAT79UW&programStatus=ACTIVE&trackedEntityInstance=PQfMcpmXeFE&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:45:40.599Z

https://play.dhis2.org/android-previous1/api/events?skipPaging=true&ouMode=ACCESSIBLE&program=ur1Edk5Oe2n&programStatus=ACTIVE&trackedEntityInstance=PQfMcpmXeFE&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:45:40.599Z

https://play.dhis2.org/android-previous1/api/system/info/

---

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

Example trackedEntityInstance uid: DhNUYU7cUNG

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

# Update enrollment

Method: PUT

url: https://play.dhis2.org/android-previous1/api/enrollments/X6lo8sMgnOS

Body:
```
{
	"created": "2017-07-24T08:18:40.216",
	"lastUpdated": "2017-07-24T08:18:40.264",
	"attributes": [{
		"value": "ina",
		"attribute": "w75KJ2mc4zz"
	}, {
		"value": "test",
		"attribute": "zDhUuAYrxNC"
	}, {
		"value": "Female",
		"attribute": "cejWyOfXge6"
	}, {
		"value": "6698666147",
		"attribute": "xs8A6tQJY0s"
	}],
	"enrollment": "X6lo8sMgnOS",
	"enrollmentDate": "2017-07-24T01:00:00.000Z",
	"followup": false,
	"orgUnit": "DiszpKrYNg8",
	"program": "ur1Edk5Oe2n",
	"status": "ACTIVE",
	"trackedEntityInstance": "mc3852EoEZ5"
}
```

https://play.dhis2.org/android-previous1/api/enrollments/X6lo8sMgnOS?fields=created,lastUpdated


For each event in the trackedentityinstance and enrollment:

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#update-event)

# Update tracked entity attribute (swipe down)

Method Put

Url:  https://play.dhis2.org/android-previous1/api/trackedEntityInstances/mc3852EoEZ5

Body:

```
{
	"created": "2017-07-24 08:18:39.275",
	"lastUpdated": "2017-07-24T07:18:39.326+0000",
	"attributes": [{
		"value": "",
		"attribute": "A4xFHyieXys"
	}, {
		"value": "",
		"attribute": "AuPLng5hLbE"
	}, {
		"value": "",
		"attribute": "FO4sWYJ64LQ"
	}, {
		"value": "",
		"attribute": "G7vUx908SwP"
	}, {
		"value": "",
		"attribute": "GUOBQt5K2WI"
	}, {
		"value": "",
		"attribute": "H9IlTX2X6SL"
	}, {
		"value": "",
		"attribute": "NDXw0cluzSw"
	}, {
		"value": "",
		"attribute": "OvY4VVhSDeJ"
	}, {
		"value": "",
		"attribute": "P2cwLGskgxn"
	}, {
		"value": "",
		"attribute": "Qo571yj6Zcn"
	}, {
		"value": "",
		"attribute": "RG7uGl4w5Jq"
	}, {
		"value": "",
		"attribute": "VHfUeXpawmE"
	}, {
		"value": "",
		"attribute": "VqEFza8wbwA"
	}, {
		"value": "Female",
		"attribute": "cejWyOfXge6"
	}, {
		"value": "",
		"attribute": "kyIzQsj96BD"
	}, {
		"value": "",
		"attribute": "lw1SqmMlnfh"
	}, {
		"value": "",
		"attribute": "n9nUvfpTsxQ"
	}, {
		"value": "",
		"attribute": "o9odfev2Ty5"
	}, {
		"value": "",
		"attribute": "ruQQnf6rswq"
	}, {
		"value": "",
		"attribute": "spFvx9FndA4"
	}, {
		"value": "ina",
		"attribute": "w75KJ2mc4zz"
	}, {
		"value": "6698666147",
		"attribute": "xs8A6tQJY0s"
	}, {
		"value": "test",
		"attribute": "zDhUuAYrxNC"
	}],
	"orgUnit": "DiszpKrYNg8",
	"relationships": [{
		"displayName": null,
		"relationship": "o51cUNONthg",
		"trackedEntityInstanceA": "mc3852EoEZ5",
		"trackedEntityInstanceB": "PQfMcpmXeFE"
	}],
	"trackedEntity": "nEenWmSyUEp",
	"trackedEntityInstance": "mc3852EoEZ5"
}
```

https://play.dhis2.org/android-previous1/api/trackedEntityInstances/mc3852EoEZ5?fields=created,lastUpdated

Update all associated enrollments:

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#update-enrollment)


Update all associated events:

  [Link](https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#update-event)



# Update event:


https://play.dhis2.org/android-previous1/api/events/YNg9AuZC5yI

Method Put

Url: https://play.dhis2.org/android-previous1/api/events/YNg9AuZC5yI

Body:

```
{
	"created": "2017-07-24T08:18:41.300",
	"lastUpdated": "2017-07-24T08:18:41.300",
	"dataValues": [{
		"value": "PE",
		"dataElement": "D7m8vpzxHDJ",
		"providedElsewhere": false,
		"storedBy": "android"
	}],
	"dueDate": "2017-07-24T01:00:00.000Z",
	"enrollment": "X6lo8sMgnOS",
	"event": "YNg9AuZC5yI",
	"eventDate": "2017-07-24",
	"orgUnit": "DiszpKrYNg8",
	"program": "ur1Edk5Oe2n",
	"programStage": "ZkbAXlQUYJG",
	"status": "SCHEDULE",
	"trackedEntityInstance": "mc3852EoEZ5",
	"coordinate": {
		"latitude": 37.421998,
		"longitude": -122.084
	}
}
```

https://play.dhis2.org/android-previous1/api/events/YNg9AuZC5yI?fields=created%2ClastUpdated


# sync a trackedentity with some enrollments and events:

Method put if exist or post if no exists:

https://play.dhis2.org/android-previous1/api/trackedEntityInstances/hBWcgRgJTgM

Body: 

```
{
	"created": "2017-07-24 08:35:24.02",
	"lastUpdated": "2017-07-24T07:35:24.049+0000",
	"attributes": [{
		"value": "",
		"attribute": "A4xFHyieXys"
	}, {
		"value": "",
		"attribute": "Agywv2JGwuq"
	}, {
		"value": "",
		"attribute": "AuPLng5hLbE"
	}, {
		"value": "",
		"attribute": "FO4sWYJ64LQ"
	}, {
		"value": "",
		"attribute": "G7vUx908SwP"
	}, {
		"value": "",
		"attribute": "GUOBQt5K2WI"
	}, {
		"value": "",
		"attribute": "H9IlTX2X6SL"
	}, {
		"value": "",
		"attribute": "KmEUg2hHEtx"
	}, {
		"value": "",
		"attribute": "NDXw0cluzSw"
	}, {
		"value": "",
		"attribute": "OvY4VVhSDeJ"
	}, {
		"value": "",
		"attribute": "P2cwLGskgxn"
	}, {
		"value": "",
		"attribute": "Qo571yj6Zcn"
	}, {
		"value": "",
		"attribute": "RG7uGl4w5Jq"
	}, {
		"value": "",
		"attribute": "VHfUeXpawmE"
	}, {
		"value": "",
		"attribute": "VqEFza8wbwA"
	}, {
		"value": "",
		"attribute": "ZcBPrXKahq2"
	}, {
		"value": "Male",
		"attribute": "cejWyOfXge6"
	}, {
		"value": "",
		"attribute": "ciq2USN94oJ"
	}, {
		"value": "2017-07-24",
		"attribute": "gHGyrwKPzej"
	}, {
		"value": "2017-07-24",
		"attribute": "iESIqZ0R0R0"
	}, {
		"value": "",
		"attribute": "kyIzQsj96BD"
	}, {
		"value": "2555",
		"attribute": "lZGmxYbs97q"
	}, {
		"value": "",
		"attribute": "lw1SqmMlnfh"
	}, {
		"value": "",
		"attribute": "n9nUvfpTsxQ"
	}, {
		"value": "",
		"attribute": "o9odfev2Ty5"
	}, {
		"value": "",
		"attribute": "ruQQnf6rswq"
	}, {
		"value": "",
		"attribute": "spFvx9FndA4"
	}, {
		"value": "pepe",
		"attribute": "w75KJ2mc4zz"
	}, {
		"value": "9051392478",
		"attribute": "xs8A6tQJY0s"
	}, {
		"value": "lusi",
		"attribute": "zDhUuAYrxNC"
	}],
	"orgUnit": "DiszpKrYNg8",
	"relationships": [{
		"displayName": null,
		"relationship": "o51cUNONthg",
		"trackedEntityInstanceA": "hBWcgRgJTgM",
		"trackedEntityInstanceB": "UtDZmrX5lSd"
	}],
	"trackedEntity": "nEenWmSyUEp",
	"trackedEntityInstance": "hBWcgRgJTgM"
}
```
https://play.dhis2.org/android-previous1/api/trackedEntityInstances/hBWcgRgJTgM?fields=created,lastUpdated


Push all the enrollments in a single call:

Method Post

Url: https://play.dhis2.org/android-previous1/api/enrollments/

Body:

```
{
	"enrollments": [{
		"attributes": [{
			"value": "2555",
			"attribute": "lZGmxYbs97q"
		}, {
			"value": "pepe",
			"attribute": "w75KJ2mc4zz"
		}, {
			"value": "lusi",
			"attribute": "zDhUuAYrxNC"
		}, {
			"value": "2017-07-24",
			"attribute": "gHGyrwKPzej"
		}],
		"enrollment": "NArQampOEB2",
		"enrollmentDate": "2017-07-24T01:00:00.000Z",
		"followup": false,
		"orgUnit": "DiszpKrYNg8",
		"program": "WSGAb5XwJ3Y",
		"status": "ACTIVE",
		"trackedEntityInstance": "hBWcgRgJTgM"
	}, {
		"attributes": [{
			"value": "pepe",
			"attribute": "w75KJ2mc4zz"
		}, {
			"value": "lusi",
			"attribute": "zDhUuAYrxNC"
		}, {
			"value": "2017-07-24",
			"attribute": "iESIqZ0R0R0"
		}],
		"enrollment": "xDPZib3a3fP",
		"enrollmentDate": "2017-07-24T01:00:00.000Z",
		"followup": false,
		"incidentDate": "2017-07-24T01:00:00.000Z",
		"orgUnit": "DiszpKrYNg8",
		"program": "uy2gU8kT1jF",
		"status": "ACTIVE",
		"trackedEntityInstance": "hBWcgRgJTgM"
	}, {
		"attributes": [{
			"value": "pepe",
			"attribute": "w75KJ2mc4zz"
		}, {
			"value": "lusi",
			"attribute": "zDhUuAYrxNC"
		}, {
			"value": "Male",
			"attribute": "cejWyOfXge6"
		}],
		"enrollment": "XkiVRQgUkOa",
		"enrollmentDate": "2017-07-24T01:00:00.000Z",
		"followup": false,
		"incidentDate": "2017-07-24T01:00:00.000Z",
		"orgUnit": "DiszpKrYNg8",
		"program": "IpHINAT79UW",
		"status": "ACTIVE",
		"trackedEntityInstance": "hBWcgRgJTgM"
	}]
}
```

https://play.dhis2.org/android-previous1/api/system/info/

Method Post

Url: https://play.dhis2.org/android-previous1/api/events/

Body:

```
{
	"events": [{
		"created": "2017-07-21T01:17:39.491",
		"lastUpdated": "2017-07-21T01:17:39.491",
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
	}, {
		"dataValues": [],
		"dueDate": "2017-07-24T01:00:00.000Z",
		"enrollment": "NArQampOEB2",
		"event": "nkz9QMTloXc",
		"eventDate": "2017-07-24",
		"orgUnit": "DiszpKrYNg8",
		"program": "WSGAb5XwJ3Y",
		"programStage": "WZbXY0S00lP",
		"status": "SCHEDULE",
		"trackedEntityInstance": "hBWcgRgJTgM",
		"coordinate": {
			"latitude": null,
			"longitude": null
		}
	}, {
		"dataValues": [],
		"dueDate": "2017-07-24T01:00:00.000Z",
		"enrollment": "xDPZib3a3fP",
		"event": "EagJAs1QzI9",
		"orgUnit": "DiszpKrYNg8",
		"program": "uy2gU8kT1jF",
		"programStage": "eaDHS084uMp",
		"status": "SCHEDULE",
		"trackedEntityInstance": "hBWcgRgJTgM",
		"coordinate": {
			"latitude": null,
			"longitude": null
		}
	}, {
		"dataValues": [],
		"dueDate": "2017-10-22T01:00:00.000Z",
		"enrollment": "xDPZib3a3fP",
		"event": "GbdLP6DB0vF",
		"orgUnit": "DiszpKrYNg8",
		"program": "uy2gU8kT1jF",
		"programStage": "grIfo3oOf4Y",
		"status": "SCHEDULE",
		"trackedEntityInstance": "hBWcgRgJTgM",
		"coordinate": {
			"latitude": null,
			"longitude": null
		}
	}, {
		"dataValues": [],
		"dueDate": "2018-04-30T01:00:00.000Z",
		"enrollment": "xDPZib3a3fP",
		"event": "RNvHrGxicbc",
		"orgUnit": "DiszpKrYNg8",
		"program": "uy2gU8kT1jF",
		"programStage": "Xgk8Wvl0jHr",
		"status": "SCHEDULE",
		"trackedEntityInstance": "hBWcgRgJTgM",
		"coordinate": {
			"latitude": null,
			"longitude": null
		}
	}, {
		"dataValues": [],
		"dueDate": "2018-05-10T01:00:00.000Z",
		"enrollment": "xDPZib3a3fP",
		"event": "kuO0AJiDUhj",
		"orgUnit": "DiszpKrYNg8",
		"program": "uy2gU8kT1jF",
		"programStage": "oRySG82BKE6",
		"status": "SCHEDULE",
		"trackedEntityInstance": "hBWcgRgJTgM",
		"coordinate": {
			"latitude": null,
			"longitude": null
		}
	}, {
		"dataValues": [{
			"value": "4",
			"dataElement": "GQY2lXrypjO",
			"providedElsewhere": false,
			"storedBy": "android"
		}],
		"dueDate": "2017-07-30T01:00:00.000Z",
		"enrollment": "XkiVRQgUkOa",
		"event": "GKHBbsN1g5N",
		"eventDate": "2017-07-24",
		"orgUnit": "DiszpKrYNg8",
		"program": "IpHINAT79UW",
		"programStage": "ZzYYXq4fJie",
		"status": "SCHEDULE",
		"trackedEntityInstance": "hBWcgRgJTgM",
		"coordinate": {
			"latitude": null,
			"longitude": null
		}
	}]
}
```

In this case only one event was updated

the response was:

```
 {
 	"httpStatus": "Conflict",
 	"httpStatusCode": 409,
 	"status": "ERROR",
 	"message": "An error occurred, please check import summary.",
 	"response": {
 		"responseType": "ImportSummaries",
 		"status": "ERROR",
 		"imported": 1,
 		"updated": 0,
 		"deleted": 0,
 		"ignored": 5,
 		"importOptions": {
 			"idSchemes": {},
 			"dryRun": false,
 			"async": false,
 			"importStrategy": "CREATE",
 			"mergeMode": "REPLACE",
 			"skipExistingCheck": false,
 			"sharing": false,
 			"skipNotifications": false,
 			"datasetAllowsPeriods": false,
 			"strictPeriods": false,
 			"strictCategoryOptionCombos": false,
 			"strictAttributeOptionCombos": false,
 			"strictOrganisationUnits": false,
 			"requireCategoryOptionCombo": false,
 			"requireAttributeOptionCombo": false
 		},
 		"importSummaries": [{
 			"responseType": "ImportSummary",
 			"status": "ERROR",
 			"description": "Event.trackedEntityInstance does not point to a valid tracked entity instance: DhNUYU7cUNG",
 			"importCount": {
 				"imported": 0,
 				"updated": 0,
 				"ignored": 1,
 				"deleted": 0
 			}
 		}, {
 			"responseType": "ImportSummary",
 			"status": "SUCCESS",
 			"importCount": {
 				"imported": 0,
 				"updated": 0,
 				"ignored": 0,
 				"deleted": 0
 			},
 			"reference": "nkz9QMTloXc",
 			"href": "https://play.dhis2.org/android-previous1/api/events/nkz9QMTloXc"
 		}, {
 			"responseType": "ImportSummary",
 			"status": "ERROR",
 			"description": "Tracked entity instance: hBWcgRgJTgM is not enrolled in program: uy2gU8kT1jF",
 			"importCount": {
 				"imported": 0,
 				"updated": 0,
 				"ignored": 1,
 				"deleted": 0
 			}
 		}, {
 			"responseType": "ImportSummary",
 			"status": "ERROR",
 			"description": "Tracked entity instance: hBWcgRgJTgM is not enrolled in program: uy2gU8kT1jF",
 			"importCount": {
 				"imported": 0,
 				"updated": 0,
 				"ignored": 1,
 				"deleted": 0
 			}
 		}, {
 			"responseType": "ImportSummary",
 			"status": "ERROR",
 			"description": "Tracked entity instance: hBWcgRgJTgM is not enrolled in program: uy2gU8kT1jF",
 			"importCount": {
 				"imported": 0,
 				"updated": 0,
 				"ignored": 1,
 				"deleted": 0
 			}
 		}, {
 			"responseType": "ImportSummary",
 			"status": "ERROR",
 			"description": "Tracked entity instance: hBWcgRgJTgM is not enrolled in program: uy2gU8kT1jF",
 			"importCount": {
 				"imported": 0,
 				"updated": 0,
 				"ignored": 1,
 				"deleted": 0
 			}
 		}, {
 			"responseType": "ImportSummary",
 			"status": "SUCCESS",
 			"importCount": {
 				"imported": 1,
 				"updated": 0,
 				"ignored": 0,
 				"deleted": 0
 			},
 			"reference": "GKHBbsN1g5N",
 			"href": "https://play.dhis2.org/android-previous1/api/events/GKHBbsN1g5N"
 		}]
 	}
 }
```

for each not pushed event:

In this case one of the events will be pushed with Post method.

The next try will be with all the events in a single call to api/events.


https://play.dhis2.org/android-previous1/api/events/CEqJFjZsTH5

```{
	"created": "2017-07-21T01:17:39.491",
	"lastUpdated": "2017-07-21T01:17:39.491",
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


At the end of the push of events:

 https://play.dhis2.org/android-previous1/api/events/ 

https://play.dhis2.org/android-previous1/api/events/GKHBbsN1g5N?fields=created,lastUpdated


And continue with this calls: https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#click-on-sync-button



# Sync after create multiples Tei

Method Post:

Url: https://play.dhis2.org/android-previous1/api/trackedEntityInstances/?strategy=CREATE_AND_UPDATE

```
{
	"trackedEntityInstances": [{
		"attributes": [{
			"value": "",
			"attribute": "A4xFHyieXys"
		}, {
			"value": "",
			"attribute": "AuPLng5hLbE"
		}, {
			"value": "",
			"attribute": "FO4sWYJ64LQ"
		}, {
			"value": "",
			"attribute": "G7vUx908SwP"
		}, {
			"value": "",
			"attribute": "GUOBQt5K2WI"
		}, {
			"value": "",
			"attribute": "H9IlTX2X6SL"
		}, {
			"value": "",
			"attribute": "NDXw0cluzSw"
		}, {
			"value": "",
			"attribute": "OvY4VVhSDeJ"
		}, {
			"value": "",
			"attribute": "P2cwLGskgxn"
		}, {
			"value": "",
			"attribute": "Qo571yj6Zcn"
		}, {
			"value": "",
			"attribute": "RG7uGl4w5Jq"
		}, {
			"value": "",
			"attribute": "VHfUeXpawmE"
		}, {
			"value": "",
			"attribute": "VqEFza8wbwA"
		}, {
			"value": "Male",
			"attribute": "cejWyOfXge6"
		}, {
			"value": "",
			"attribute": "kyIzQsj96BD"
		}, {
			"value": "",
			"attribute": "lw1SqmMlnfh"
		}, {
			"value": "",
			"attribute": "n9nUvfpTsxQ"
		}, {
			"value": "",
			"attribute": "o9odfev2Ty5"
		}, {
			"value": "",
			"attribute": "ruQQnf6rswq"
		}, {
			"value": "",
			"attribute": "spFvx9FndA4"
		}, {
			"value": "multiple tei",
			"attribute": "w75KJ2mc4zz"
		}, {
			"value": "4572616472",
			"attribute": "xs8A6tQJY0s"
		}, {
			"value": "1",
			"attribute": "zDhUuAYrxNC"
		}],
		"orgUnit": "DiszpKrYNg8",
		"relationships": [],
		"trackedEntity": "nEenWmSyUEp",
		"trackedEntityInstance": "bi6VzLOVv7e"
	}, {
		"attributes": [{
			"value": "",
			"attribute": "A4xFHyieXys"
		}, {
			"value": "",
			"attribute": "AuPLng5hLbE"
		}, {
			"value": "",
			"attribute": "FO4sWYJ64LQ"
		}, {
			"value": "",
			"attribute": "G7vUx908SwP"
		}, {
			"value": "",
			"attribute": "GUOBQt5K2WI"
		}, {
			"value": "",
			"attribute": "H9IlTX2X6SL"
		}, {
			"value": "",
			"attribute": "NDXw0cluzSw"
		}, {
			"value": "",
			"attribute": "OvY4VVhSDeJ"
		}, {
			"value": "",
			"attribute": "P2cwLGskgxn"
		}, {
			"value": "",
			"attribute": "Qo571yj6Zcn"
		}, {
			"value": "",
			"attribute": "RG7uGl4w5Jq"
		}, {
			"value": "",
			"attribute": "VHfUeXpawmE"
		}, {
			"value": "",
			"attribute": "VqEFza8wbwA"
		}, {
			"value": "Female",
			"attribute": "cejWyOfXge6"
		}, {
			"value": "",
			"attribute": "kyIzQsj96BD"
		}, {
			"value": "",
			"attribute": "lw1SqmMlnfh"
		}, {
			"value": "",
			"attribute": "n9nUvfpTsxQ"
		}, {
			"value": "",
			"attribute": "o9odfev2Ty5"
		}, {
			"value": "",
			"attribute": "ruQQnf6rswq"
		}, {
			"value": "",
			"attribute": "spFvx9FndA4"
		}, {
			"value": "multiple tei 2",
			"attribute": "w75KJ2mc4zz"
		}, {
			"value": "4224985508",
			"attribute": "xs8A6tQJY0s"
		}, {
			"value": "2",
			"attribute": "zDhUuAYrxNC"
		}],
		"orgUnit": "DiszpKrYNg8",
		"relationships": [],
		"trackedEntity": "nEenWmSyUEp",
		"trackedEntityInstance": "vIAXpUei8Nc"
	}]
}
```

https://play.dhis2.org/android-previous1/api/system/info/

Method post

Url: https://play.dhis2.org/android-previous1/api/enrollments/

Body:

```
{
	"enrollments": [{
		"attributes": [{
			"value": "multiple tei",
			"attribute": "w75KJ2mc4zz"
		}, {
			"value": "1",
			"attribute": "zDhUuAYrxNC"
		}, {
			"value": "Male",
			"attribute": "cejWyOfXge6"
		}, {
			"value": "4572616472",
			"attribute": "xs8A6tQJY0s"
		}],
		"enrollment": "rXtiaU3NDYo",
		"enrollmentDate": "2017-07-24T01:00:00.000Z",
		"followup": false,
		"orgUnit": "DiszpKrYNg8",
		"program": "ur1Edk5Oe2n",
		"status": "ACTIVE",
		"trackedEntityInstance": "bi6VzLOVv7e"
	}, {
		"attributes": [{
			"value": "multiple tei 2",
			"attribute": "w75KJ2mc4zz"
		}, {
			"value": "2",
			"attribute": "zDhUuAYrxNC"
		}, {
			"value": "Female",
			"attribute": "cejWyOfXge6"
		}, {
			"value": "4224985508",
			"attribute": "xs8A6tQJY0s"
		}],
		"enrollment": "KM3M0fwVxUC",
		"enrollmentDate": "2017-07-24T01:00:00.000Z",
		"followup": false,
		"orgUnit": "DiszpKrYNg8",
		"program": "ur1Edk5Oe2n",
		"status": "ACTIVE",
		"trackedEntityInstance": "vIAXpUei8Nc"
	}]
}
```

 https://play.dhis2.org/android-previous1/api/system/info/

Method post

Url: https://play.dhis2.org/android-previous1/api/events/

Body:

```
{
	"events": [{
		"dataValues": [],
		"dueDate": "2017-07-24T01:00:00.000Z",
		"enrollment": "rXtiaU3NDYo",
		"event": "Wg9OmCrIwX8",
		"orgUnit": "DiszpKrYNg8",
		"program": "ur1Edk5Oe2n",
		"programStage": "ZkbAXlQUYJG",
		"status": "SCHEDULE",
		"trackedEntityInstance": "bi6VzLOVv7e",
		"coordinate": {
			"latitude": null,
			"longitude": null
		}
	}, {
		"dataValues": [],
		"dueDate": "2017-07-24T01:00:00.000Z",
		"enrollment": "KM3M0fwVxUC",
		"event": "u3DE3nCzsf1",
		"orgUnit": "DiszpKrYNg8",
		"program": "ur1Edk5Oe2n",
		"programStage": "ZkbAXlQUYJG",
		"status": "SCHEDULE",
		"trackedEntityInstance": "vIAXpUei8Nc",
		"coordinate": {
			"latitude": null,
			"longitude": null
		}
	}]
}
```

 https://play.dhis2.org/android-previous1/api/system/info/


And continue with this calls: https://github.com/EyeSeeTea/dhis2-android-trackercapture/wiki#click-on-sync-button


# Sync Tracked entity instance


Sync Tracked Entity Instances if exists:

 https://play.dhis2.org/android-previous1/api/trackedEntityAttributes/xs8A6tQJY0s/generateAndReserve?numberToReserve=2

for each tracked Entity Instance in local DB:


Example trackedEntityInstances uid: xs8A6tQJY0s 

Example last updated local date: 2017-07-21T01:01:20.140Z

 https://play.dhis2.org/android-previous1/api/trackedEntityInstances/PQfMcpmXeFE

https://play.dhis2.org/android-previous1/api/enrollments?skipPaging=true&ouMode=ACCESSIBLE&trackedEntityInstance=PQfMcpmXeFE&fields=[:all]&filter=lastUpdated:gt:2017-07-21T01:01:20.140Z

events for each program and tracked entity:

Example program uid: IpHINAT79UW

Example trackedEntityInstances uid: xs8A6tQJY0s 

Example last updated local date: 2017-07-21T01:01:20.140Z

https://play.dhis2.org/android-previous1/api/events?skipPaging=true&ouMode=ACCESSIBLE&program=IpHINAT79UW&programStatus=ACTIVE&trackedEntityInstance=PQfMcpmXeFE&fields=[:all]&filter=lastUpdated:gt:2017-07-21T01:01:20.140Z

Enrolments for each program and tracked entity:

https://play.dhis2.org/android-previous1/api/enrollments?skipPaging=true&ouMode=ACCESSIBLE&trackedEntityInstance=UtDZmrX5lSd&fields=[:all]&filter=lastUpdated:gt:2017-07-21T00:57:04.046Z