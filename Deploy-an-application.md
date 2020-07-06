
This section guides you through the deployment of an integrated application in the ADES.
Specific pages of this guide describes the integrated application

- What is an [Integrated Application](Integrated-Application) 📦
- How to [Integrate an Application]() 🛠️

We assume you have a Integrated Applicattion to be deployed. Otherwise there is a [sample application](https://github.com/EOEPCA/proc-ades/tree/develop/test/sample_apps/metadata_extractor) we will use in this example.

## Locating Deploy/Undeploy services

When you had the [ADES running](Running-ADES.md), it already exposes bootstrap services:

| Service Identifier        | Description                                                                                                                    |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| eoepcaadesdeployprocess   | **Eoepca Deploy Process** is a service to deploy a new application in the ADES as a processing service available.              |
| eoepcaadesundeployprocess | **Eoepca Undeploy Process** is a service to remove a previously deployed processing service available.                         |
| GetStatus                 | **GetStatus** is a system service used to monitor the status of a job being executed and to retrieve the results when complete |

The first service `eoepcaadesdeployprocess` is the embedded service that we will use to deploy our first application.

## Submitting the application for deployment

For deploying an application as a processing service on the ADES, you need the following items:

- A [Common Workflow Language (CWL)](https://www.commonwl.org/) file describing the application workflow with commands, inputs, outputs...
- A [OGC Web Services Context Document (OWS Context)](http://www.owscontext.org/) describing the application resources and referencing the previously listed CWL file
- A JSON document that will be the payload of the deployment request job specifying as input the OWS Context document.

The input files used for this guide are present in the [sample application](https://github.com/EOEPCA/proc-ades/tree/develop/test/sample_apps/metadata_extractor) folder with

- [workflow.cwl](https://raw.githubusercontent.com/EOEPCA/proc-ades/develop/test/sample_apps/metadata_extractor/workflow.cwl) : CWL file describing the application workflow
- [ows.xml](https://raw.githubusercontent.com/EOEPCA/proc-ades/develop/test/sample_apps/metadata_extractor/ows.xml) : OWS Context file wrapping the application
- [deployment.json](https://raw.githubusercontent.com/EOEPCA/proc-ades/develop/test/sample_apps/metadata_extractor/deployment.json) : data payload for the deployment request :
  
    ```json
    {
        "inputs": [
            {
                // Application reference input
                "id": "applicationPackage",
                "input": {
                    "format": {
                        "mimeType": "application/xml"
                    },
                    "value": {
                        // link to the OWS Context document
                        "inlineValue": "https://raw.githubusercontent.com/EOEPCA/proc-ades/develop/test/sample_apps/metadata_extractor/ows.xml"
                    }
                }
            }
        ],
        "outputs": [
            {
                "format": {
                    "mimeType": "string",
                    "schema": "string",
                    "encoding": "string"
                },
                "id": "deployResult",
                "transmissionMode": "value"
            }
        ],
        "mode": "async",
        "response": "raw"
    }
    ```

Now, we will submit the deployment job as we would do with any other processing services.
Here is a shell command using curl.

```shell script
curl -v -L -X POST "http://localhost/wps3/processes/eoepcaadesdeployprocess/jobs" -H  \
  "accept: application/json" -H  "Prefer: respond-async" -H  "Content-Type: application/json" -d@deployment.json
```

Curl command should proceed this way

```text
>   "accept: application/json" -H  "Prefer: respond-async" -H  "Content-Type: application/json" -d@deploy.json
* About to connect() to localhost port 7777 (#0)
*   Trying 127.0.0.1...
* Connected to localhost (127.0.0.1) port 7777 (#0)
> POST /wps3/processes/eoepcaadesdeployprocess/jobs HTTP/1.1
> User-Agent: curl/7.29.0
> Host: localhost:7777
> accept: application/json
> Prefer: respond-async
> Content-Type: application/json
> Content-Length: 543
>
* upload completely sent off: 543 out of 543 bytes
< HTTP/1.1 201 Created
< Date: Mon, 25 May 2020 14:11:43 GMT
< Server: Apache/2.4.6 (CentOS)
< X-Powered-By: ZOO@ZOO-Project
< Location: /watchjob/processes/eoepcaadesdeployprocess/jobs/a93616e8-9e91-11ea-a71d-0242ac110002
< Transfer-Encoding: chunked
< Content-Type: application/json;charset=UTF-8
<
* Connection #0 to host localhost left intact
```

So we can see a `HTTP 201 Created` response that acknowledge the creation of the  deployment job of our application

> 💡 Beware that at this level the application is not yet a processing services. The `HTTP 201 created` refers to the job that is in charge of deploying you application as a service in the ADES. If you want more information about this deployment process and the underlying operations, please refer to the ADES design document, section [Services](https://eoepca.github.io/proc-ades/current/#_ades_core_engine)

After few seconds, the new processing service will appear in the list of available services.
Let's do the the OGC API - Processes listing REST query

```shell script
curl -s -L "http://localhost/wps3/processes" -H "accept: application/json"
```

and the output should include

```json
...
{
      "id": "eo_metadata_generation_1_0",
      "title": "Earth Observation Metadata Generation",
      "abstract": "Earth Observation Metadata Generation",
      "version": "1.0.0.0",
      "jobControlOptions": [
        "sync-execute",
        "async-execute",
        "dismiss"
      ],
      "outputTransmission": [
        "value",
        "reference"
      ],
      "links": [
        {
          "rel": "canonical",
          "type": "application/json",
          "title": "Process Description",
          "href": "/watchjob/processes/eo_metadata_generation_1_0/"
        }
      ]
    }
...
```

Now, let's ask for a more detailed description of the newly deployed processing service

```shell script
curl -s -L "http://localhost/wps3/processes/eo_metadata_generation_1_0" -H "accept: application/json"
```

The web service will return a comprehensive document describing all processing service inputs and outputs as defined by our application.

```json
{
  "process": {
    "id": "eo_metadata_generation_1_0",
    "title": "Earth Observation Metadata Generation",
    "abstract": "Earth Observation Metadata Generation",
    "version": "1.0.0.0",
    "jobControlOptions": [
      "sync-execute",
      "async-execute",
      "dismiss"
    ],
    "outputTransmission": [
      "value",
      "reference"
    ],
    "links": [
      {
        "rel": "canonical",
        "type": "application/json",
        "title": "Execute End Point",
        "href": "/watchjob/processes/eo_metadata_generation_1_0/jobs/"
      }
    ],
    "inputs": [
      {
        "id": "input_file",
        "title": "EO input file",
        "abstract": "Mandatory input file to generate metadata for",
        "minOccurs": "1",
        "maxOccurs": "0",
        "input": {
          "formats": [
            {
              "default": true,
              "mimeType": "application/json"
            },
            {
              "default": false,
              "mimeType": "application/json"
            },
            {
              "default": false,
              "mimeType": "application/yaml"
            },
            {
              "default": false,
              "mimeType": "application/atom+xml"
            },
            {
              "default": false,
              "mimeType": "application/opensearchdescription+xml"
            }
          ]
        }
      }
    ],
    "outputs": [
      {
        "id": "results",
        "title": "Outputs blah blah",
        "abstract": "results",
        "output": {
          "literalDataDomains": [
            {
              "dataType": {
                "name": "string"
              },
              "valueDefinition": {
                "anyValue": true
              }
            }
          ]
        }
      }
    ]
  }
}

```

Our application is now deployed as a processing service, it is time to [Submit a processing job](Submit-a-processing-job) to the ADES.

All requests are subject to authentication, all requests without the "JWT" header will be run as "anonymous". The "anonymous"  can't deploy a service.

To perform a simple test you can add the header:

```
-H "Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6IlJTQTEifQ.eyJhY3RpdmUiOnRydWUsImV4cCI6MTU5MzUxNTU2NSwiaWF0IjoxNTkzNTExOTY1LCJuYmYiOm51bGwsInBlcm1pc3Npb25zIjpbeyJyZXNvdXJjZV9pZCI6ImI3Y2FkZTVjLTM3MmYtNGM4Ny1iZTgyLWE3OTU2NDk4ZTcyOSIsInJlc291cmNlX3Njb3BlcyI6WyJBdXRoZW50aWNhdGVkIiwib3BlbmlkIl0sImV4cCI6MTU5MzUxNTU2NCwicGFyYW1zIjpudWxsfV0sImNsaWVudF9pZCI6IjYxY2UyOGQ1LWFhMTYtNGRkYy04NDJmLWZjYzE1OGQzMTVmYSIsInN1YiI6bnVsbCwiYXVkIjoiNjFjZTI4ZDUtYWExNi00ZGRjLTg0MmYtZmNjMTU4ZDMxNWZhIiwiaXNzIjpudWxsLCJqdGkiOm51bGwsInBjdF9jbGFpbXMiOnsiYXVkIjpbIjYxY2UyOGQ1LWFhMTYtNGRkYy04NDJmLWZjYzE1OGQzMTVmYSJdLCJzdWIiOlsiZWIzMTQyMWUtMGEyZS00OTBmLWJiYWYtMDk3MWE0ZTliNzhhIl0sInVzZXJfbmFtZSI6WyJhZG1pbiJdLCJpc3MiOlsiaHR0cHM6Ly9lb2VwY2EtZGV2LmRlaW1vcy1zcGFjZS5jb20iXSwiZXhwIjpbIjE1OTM1MTU1NjQiXSwiaWF0IjpbIjE1OTM1MTE5NjQiXSwib3hPcGVuSURDb25uZWN0VmVyc2lvbiI6WyJvcGVuaWRjb25uZWN0LTEuMCJdfX0.sokxHeXnPZ-aDOULyiOvSDvkAI4zjgp8amjHiZ2b1SupZ5eIdQI_1V8lZ9FzNh_xbhNoGBBizCrv4mAekjU4iVZaFtA9Z7JVmP14bvzal-fNSRBJjr809Y4P3J5n8rOF0mwk2JAsM4gbomrlHLGq1iT3gn8ptYXCE3OOogEG9wFSScnuKcWUbuieRET3BWZLmOdH94XJRaxAP8zHxiI1bNp8NjPETsfTJFHRsN3N1C65G_sOUUb6tSQUwtESFaCNHtA3uU87Q3Yt_-gr4XP5i_dPQ-ftcFJfYmvBF17Fn_PnM0LeaNN4eW9J_giu6E7k-6mxbu8qMwMEHrUGNarB7Q"
```
