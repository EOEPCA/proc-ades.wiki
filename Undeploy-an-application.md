## Undeploy an application

For undeploying an application from the ADES execute an HTTP DELETE request to the process endpoint. 

| Method  | Path | Headers | Status Code
|---|---|---|---|
|DELETE| /{WORKSPACE_NAME}/wps3/processes/{PROCESS_ID} | <ul><li>(Optional) Authorization: Bearer ***</li></ul>| 204



**App undeploy example**:

Following is an example of how to to undeploy a processing service application using curl.

```sh
curl --location --request DELETE "http://{HOSTNAME:PORT}/{WORKSPACE_NAME}/wps3/processes/snuggs-0_3_0"
```
