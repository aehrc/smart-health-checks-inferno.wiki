## About the data for the PATCH tests: 

All data for these tests is kept in the generated demodata.yml file. This file has a section called "patch_body_list", which is a dictionary split by resourceType.
To add data to this demodata file, you need to include a Bundle resource in JSON format with Parameters resources for the PATCH operation. You can check an example of this here: https://github.com/aehrc/smart-health-checks-inferno/blob/main/patch-bundle.json
You can also update this file and then regenerate the suite. 

## How tests for CREATE interactions work
This type of test uses data to send a POST request to the FHIR server with a request body. The request body consists of a FHIR resource in JSON format. This resource data can be added from the RESOURCE_BODY_LIST storage. This storage is populated with FHIR resources from the Implementation Guide source, as well as additional JSON files included via config.suite.extra_json_paths.
When the POST request is sent, the suite waits for the response and then performs the following steps:
1. Checks the correctness of the status
2. Check the response content
3. Saves the ID as a teardown candidate — to be used in future PATCH and UPDATE tests

## How tests for PATCH interactions work
The behavior is the same: it uses data to make a request. This data can be added from the PATCH_BODY_LIST storage. This storage is populated with Parameters FHIR resources taken from Bundle entries that use the PATCH request method. It is also populated with FHIR resources from the Implementation Guide source and additional JSON files included via config.suite.extra_json_paths.
The target resource for the PATCH is the resource most recently registered as a teardown candidate with the same resourceType.

## Is it possible to control the resource ID for PATCH/UPDATE?
User can use Extra Transaction Bundle field

## Does it make sense to keep request.url for the PATCH Bundle since it is not used?
For the generator, it does not matter, but we should keep it to maintain a valid FHIR resource.

## What happens if there are no teardown candidates for the PATCH test?
It will result in an error. However, this situation is unrealistic because all PATCH interactions are preceded by CREATE interactions.

## Observation: _sort is mandatory to support but isn’t tested. Is it possible to include this?
A: The _sort search parameter is ignored because there is no SearchParameter definition for this parameter in the IG.

