# Running as AWS Lambda Design (WIP)

## Requirements

* Support the AWS Lambda request object
* Support requests routing, similar to [express.js routing](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/routes)
* For development purposes, there should be an easy way to call any handler from the command line
* Support request mapping to restful format such as /account or /account/:id
* Standard data structure to return status code.
* Access to header and query string objects both as map


 
## Design

## TODO / Open Issues

* Running as standalone HTTP(S) server?
* Support FCGI? Could allow integration for Nginx integration for example. Rename the page to something like "NGS server" then?

## Resources

* https://aws.amazon.com/blogs/compute/scripting-languages-for-aws-lambda-running-php-ruby-and-go/