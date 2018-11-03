# NGS Data Model Design - WIP

This page describes data model that NGS will be using to manipulate resources. Resource is any kind of external object. Examples:

* EC2 instance
* Terraform logical resource
* File
    * On local machine
    * In S3 bucket

## Requirements

* Unified resource manipulation API. The work has been started in the `AWS` library, see **Resource API methods** below.
* Easy way to correlate and operate on resources from different systems. This is especially important for the UI. For example, an AWS Instance can have information about it coming from different sources:
    * EC2 (describe-instances API call)
    * EC2 (instance load balancer health information)
    * CloudTrail (created time, created by user, modified time, modified by user fields)
    * Consul (and service checks)
    * Monitoring system (instance services status)
    * Graphing system
    * Terraform/CloudFormation (logical resource name)
    * Output (probably processed) of an SSH command executed against the server

## Design

* Each resource type will have schema definition
* Schema will contain
  * Fields names and types
  * Fields properties (such as: read-only, auto-generated, field is unique id)
    * These will be NGS types? Will allow something like `if f is UniqueId { ... }`.
  * CLI (and other?) commands used to retrieve and update any particular field
  * Relations between resources (between types as well as between )
    * Directed arrows with types. Examples:
        * EC2 instance -> is in VPC -> VPC
        * Subnet -> is in VPC -> VPC
        * EC2 instance -> has disk -> EBS volume
        * ELB -> has instance -> EC2 instance
        * AWS Lambda -> uses artifact -> S3 Object
    * For each relation type:
        * Required? For example EC2 VPC instance is required to have "is in VPC" arrow
        * API methods to establish and tear down relation ???
* Resource API methods
  * `create` - creates a resource with given properties
  * `delete` - deletes given resource
  * `converge` - create or update a resource to converge to specified properties.
    * have a way to specify properties that will not be converged to but only used during creation

## Remarks

* AWS boto has JSON files which describe different services and possible API calls.
    * Included
        * Data structures to pass when calling API
        * Data structures returned from API call
    * Not included
        * The model - what are the fields and types of the objects.
            * The data structures which describe API call results include pagination, idempotency tokens, etc. It's not easily to guess where the resources are in the data structure.
            * Not all semantic data is present. For example, `InstanceId` is just a `String`. In practice it's unique id.
        * Filters description. That's also the reason that AWS CLI does not have filters completion.

## Open Issues / TODO

* Bring ideas to make development of `na` easier.
* `converge` is not allowed to delete and the create a replacing resource in order to "modify" read-only properties such as AWS Instance AMI. Maybe this should be allowed under the condition that it will not surprise the caller, maybe `allow_delete=true` or `delete_policy=...` or something similar.
* Servers and containers
* Ability to create DAG of described resources and parallelize similar to Terraform?
    * Doesn't fit the simple top-to-bottom execution model.
    * Doesn't fit "it's just a library for simpler more powerful coding" model.
    * Great performance boost.
    * Need to think about general DAG facility in NGS, maybe then it will fit well.
