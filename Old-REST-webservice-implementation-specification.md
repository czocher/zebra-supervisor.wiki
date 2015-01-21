## GetSession and EndSession

The ZEBRA Supervisor expects every Node to greet itself. Greeting is performed by sending a GET request to:

`https://supervisor-host.com/rest/getsession/nodename/{the name of the node}/nodekey/{the nodes private key}/`

The first time this query is performed it will return with a HTTP 401 (Unauthorized) response while a new Node entry will be created in the Supervisor database backend with the "authorized" field set to false.

Every next query to this webservice will return a HTTP 409 (Conflict) response until the Node's status changes fron authorized == false to authorized == true (an admin must perform this operation from the Supervisors control panel).

When the Node shall be authorized by an admin the next `getsession` query shall return the following response:

```
<session>
  <id>{a unique GUID session id}</id>
  <expires>{a unix timestamp which tell when the session id will expire}</expires>
</session>
```

When the expiration time given in the above response passes the session id stops being valid. The Supervisor shall again respond with a HTTP 409 (Conflict) to any request with an expired session id. A new `getsession` query is required to get a new session id.

When a Node is about to turn off it should revoke it's session id by making a query to the endsession webservice:

`https://supervisor-host.com/rest/endsession/sessionid/{the session id}/`

The authorization stays valid (the Supervisor remembers the Node) but the session is treated as if it expired.

## PostReport

The PostReport webservice is located under:

`https://supervisor-host.com/rest/postreport/sessionid/{the session id}/`

it allows the Node to post its hardware and software configuration and capabilities report.

The body of the POST request should look as follows:

```
<report>
  <version>{the node software version string, any string is valid}</version>
  <memory>{the Node's memory in KB}</memory>
  <disk>{the Node's disk space in MB}</disk>
  <frequency>{the Node's CPU frequency}</frequency>
  <languages>
    <language>{name of the first programming language the Node can compile}</language>
    <language>{name of the second programming language the Node can compile}</language>
    <language>{etc.}</language>
    <language>{example:}</language>
    <language>Python</language>
  </languages>
</report>
```

This webservice serves only as a information source for the admin.

## GetConfig

`https://supervisor-host.com/rest/getconfig/sessionid/{the session id}/`

This webservice is not implemented yet but in the future it will serve as a global repository for Node configuration files.

## GetSubmission and PostSubmission

`https://supervisor-host.com/rest/getsubmission/sessionid/{the session id}/`

This webservice enables the Node to request a submission for evaluating. If there are no submissions waiting to be judged, the webservice returns a HTTP 404 (Not Found) response.

Otherwise it shall return a submission for judging with a following response:

```
<submission>
  <sid>{submission id}</sid>
  <pid>{submission problem codename}</pid>
  <active>{1 if submission contest is active, 0 otherwise}</active>
  <lang>{submission language}</lang>
  <content>{submission source}></content>
</submission>
```

When a Node is granted a submission for judging the status of the submission changes from `Waiting` to `Judgind`.

`https://supervisor-host.com/rest/postsubmission/sessionid/{the session id}/submissionid/{the submissions id}/`

The `postsubmission` webservice serves as a mean to send evaluated submissions. It expects the following POST body:

```
<submission>
  <status>{0 if there was an error while judging or cannot judge, 1 if everything went ok}</status>
  <compilelog>{the information/warnings given by the compiler/interpreter while compiling the submission}</compilelog>
  <results>
    <result>
     <returncode>{the returncode of the submission}</returncode>
     <mark>{1 or 0 depending on if the test was passed or not}</mark>
     <time>{the time the program required to finish}</time>
    </result>
    <result>...</result>
    ...
  </results>
</submission>
```

If everything went well the submission.score field should be set to the number of results with mark=1/number of all results for the given submission, and the status should be set to Judged. The webservice returns a HTTP 200 (OK) on success.

## GetTests

`https://supervisor-host.com/rest/gettests/sessionid/{the session id}/problemid/{problem id}/{in|out|conf|timestamp}/`

The `gettests` webservice allows a Node to download the needed tests for a problem if it doesn't have the required test files, or check if the tests on the Supervisor are newer than the tests on the Node.

When sending a request to:

`https://supervisor-host.com/rest/gettests/sessionid/{the session id}/problemid/{the problem id}/timestamp/`

the Supervisor should respond with a HTTP 200 (OK) consisting of:

```
<test>
  <in>{input test file timestamp}</in>
  <out>{output test file timestamp}</out>
  <conf>{conf test file timestamp}</conf>
</test>
```

Requests to the other urls:

`https://supervisor-host.com/rest/gettests/sessionid/{the session id}/problemid/{the problem id}/{in|out|conf}/`

return a application/octet-stream (binary file) with the given test files (input, output or config).

## The basic order of operations

1. GetSession
2. PostReport
3. GetConfig (not implemented yet)
4. GetSubmission
5. GetTests (if required)
6. PostSubmission
7. GetSubmission
8. GetTests (if required)
9. PostSubmission etc.
10. EndSession (on finish)

## Troubleshooting

The WebService responds with a HTTP 400 (Bad Request) then the request body was invalid (check if the content type of the request body is set to application/xml).

The WebService reponds with a HTTP 401 (Unauthorized) when the Node is unknown to the Supervisor.

The WebService reponds with a HTTP 404 (Not Found) when the request URL is invalid or when there are no submissions for the given node to evaluate.

The WebService reponds with a HTTP 409 (Conflict) when the Nodes session id expired.

The WebService responds with a HTTP 200 (OK) on success.