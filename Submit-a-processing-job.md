In this section, we will create a processing job a from the previously [deployed application](Deploy-an-application.md).

## Prepare the job order payload

We first create the job order JSON file `job_order.json` describing our input parameters following thew input specification from the processing services description.

```json
{
  "inputs": [
    {
      "id": "input_file",
      "input": {
        "format": {
          "mimeType": "application/atom+xml"
        },
        "value": {
          "inlineValue": "https://catalog.terradue.com/sentinel3/search?uid=S3B_SL_1_RBT____20200520T050759_20200520T051059_20200520T060015_0179_039_105_0360_LN2_O_NR_004"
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
      "id": "results",
      "transmissionMode": "value"
    }
  ],
  "mode": "async",
  "response": "raw"
} 
```

Let's submit the job order with a curl command line using the OGC API interface

```shell script
curl -v -L -X POST "http://localhost/wps3/processes/eo_metadata_generation_1_0/jobs" \
    -H "accept: application/json" -H  "Prefer: respond-async" -H  "Content-Type: application/json" -d@app_params.json
```

The command line's result should be similar to

*TODO << place here the response with the redirect to the get status >>*

The server replied with a `HTTP 201 created` acknowledging the job sucessfully created.
*It also contains a redirect link to the job on the ADES*

We also can see the newly created job by querying the current job list.

```shell script
curl -s -L "http://localhost/wps3/processes/eo_metadata_generation_1_0/jobs" -H "accept: application/json"
```

And the result should include a new job with the same identifier returned by the job submission query

```json
[
  ...
  {
    "id": "06223bbe-9e9e-11ea-8f64-a0c5899f98fe",
    "infos": {
      "status": "successful",
      "message": "ZOO-Kernel successfully run your service!",
      "links": [
        {
          "Title": "Status location",
          "href": "/watchjob/processes/eo_metadata_generation_1_0/jobs/06223bbe-9e9e-11ea-8f64-a0c5899f98fe"
        },
        {
          "Title": "Result location",
          "href": "/watchjob/processes/eo_metadata_generation_1_0/jobs/06223bbe-9e9e-11ea-8f64-a0c5899f98fe/result"
        }
      ]
    }
  }
  ...
]

```

We can see 2 links in the response:

1. A status location where we can poll regurarly the status of this job
 
    ```shell script
    curl -s -L "http://localhost/watchjob/processes/eo_metadata_generation_1_0/jobs/06223bbe-9e9e-11ea-8f64-a0c5899f98fe" -H "accept: application/json"
    ```
2. A result location available when the job is complete

    ```shell script
    curl -s -L "http://localhost/watchjob/processes/eo_metadata_generation_1_0/jobs/06223bbe-9e9e-11ea-8f64-a0c5899f98fe/result" -H "accept: application/json"
    ```

This last link will return the following response when the job is complete

```json
{
  "outputs": [
    {
      "id": "results",
      "value": {
        "results": "https://nx10438.your-storageshare.de/remote.php/dav/files/eoepca-demo-storage/fad0bd5c-a95c-11ea-9a94-08002798a283eo-metadata-generation-1-0/S3B_SL_1_RBT____20200520T050759_20200520T051059_20200520T060015_0179_039_105_0360_LN2_O_NR_004.atom"
      }
    }
  ]
}
```

It includes a link to the resource manager hosting the processing results. In the current ADES version, the result is uploaded to a Nextcloud file server where the results files can be simply downloaded

```shell script
curl -u eoepca-demo-storage:somepassword123 https://nx10438.your-storageshare.de/remote.php/dav/files/eoepca-demo-storage/fad0bd5c-a95c-11ea-9a94-08002798a283eo-metadata-generation-1-0/S3B_SL_1_RBT____20200520T050759_20200520T051059_20200520T060015_0179_039_105_0360_LN2_O_NR_004.atom -o /tmp/metadata.atom
```
