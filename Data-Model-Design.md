# NGS Data Model Design

This page describes data model that NGS will be using to manipulate resources. Resource is any kind of external object. Examples:

* EC2 instance
* Terraform logical resource
* File

## Requirements

* Unified resource manipulation API. The work has been started in the `AWS` library, see **Resource API methods** below.

## Design

* Each resource type will have schema definition
* Schema will contain
  * Fields names and types
  * Fields properties (such as: read-only, auto-generated, field is unique id)
  * CLI (and other?) commands used to retrieve and update any particular field
* Resource API methods
  * `create`
  * `delete`
  * `converge`
