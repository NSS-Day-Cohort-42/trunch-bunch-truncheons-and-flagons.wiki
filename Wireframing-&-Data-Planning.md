# Trunch Bunch

### Wireframe 

<img src="https://raw.githubusercontent.com/NSS-Day-Cohort-42/trunch-bunch-truncheons-and-flagons/master/images/sketchboard/wireframe-v2.png" alt="Wireframe version 2">


### Data Structure
>Accessing the server in terminal:`~cd workspace/trunch-bunch-truncheons-and-flagons/api` then `json-server -p 8088 -w database.json`

>*teams* [
>>{
>>"id": `number`,
>>"name": `string`,
>>"timestamp": `date`
>>},
>]

>>*players* [
>>{
>>"id": `number`,
>>"nameFirst": `string`,
>>"nameLast": `string`,
>>"countryOrigin": `string`,
>>"teamId": `number`
>>},
>]

>*teamScores* [
>>{
>>"id": `number`,
>>"gameScore": `number`,
>>"teamId": `number,
>>"gameTimeStamp": `date
>>},
>]

### eventHub Agreements

scripts/teams/TeamForm.js

>>eventHub: ".container"
>>Event type: _browser generated_
>>Event: "click"
>>Event Target: #teamButton
>>Dispatching: _undefined_;
>>Payload: _undefined_;
>>Expected Result: When the user clicks the "Create Team" button, a new team object is added to the teams database with the input value as the value of the "name" key.

scripts/teams/TeamProvider.js

>>eventHub: ".container"
>>Event type: _custom_
>>Event: "state change"
>>Event Target: _undefined_
>>Dispatching: teamStateChangedEvent
>>Payload: _undefined_
>>Expected Result: When a change occurs in the state of the teams database, notification of the event is broadcasted to the eventHub.

