# Data Module : fhireval.data
All data should be added, as JSON files (with .json extension) to the module, fhireval.data. Each JSON file will contain a single "object", though, the object can contain many FHIR instances from multiple resources. 

The top-level object will have two properties: groupname and resources

## groupname
**groupname** is a string that can be used by the test functions to find the resources and will likely be named after the group providing the test data which covers their specific use cases. 

## resources
**resources** is a single object that contains as properties one or more FHIR resource names, such as Patient, Speciment, etc. These properties point to a list containing valid FHIR instance objects (i.e. the objects contained within this array should have a "resourceType" and any other meaningful properties associated with a valid FHIR instance of the intended type). 

For cases where the same resource type is used for different purposes such as Condition being used for both "Phenotype" and "Disease" Profiles, data creators can lump them all together or group them in different files under the same "groupname" if that makes it easier to find for making corrections or just for the sake of readability. 

# Helper Functions
This will probably grow over time, but for now there are just two:

## delete_content_for_resource(host, resource_type, records)
This function is intended to be used for cleanup, both before tests are run and after. This function is a bit expensive, since it has to perform a query against the FHIR server for the first identifier found in the JSON object to get it's ID and then delete it. 

## load_test_data()
For now, this function will load all of the test data and keep it in memory, returning the same data after it has been called the first time. The structure returned will be of the form: {groupname: { resource: [fhir_object] } }

### Future Considerations
Because all data is loaded at once and persists until the tests are completed, we may need to revisit this if the test data ends up becoming sizable enough to cause trouble for some users.