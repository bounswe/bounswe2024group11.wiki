#  Introduction
The OpenAPI Specification (OAS) offers a standardized interface for HTTP APIs, enabling easy discovery and understanding of service capabilities without needing source code or extensive documentation. 

With OAS, developers can generate documentation, servers, clients, and testing tools in different programming languages, simplifying API development and enhancing interoperability.
# Definitions
## OpenAPI Document
A self-contained or composite resource which defines or describes an API or elements of an API. 

The OpenAPI document MUST contain at least one [paths](https://swagger.io/specification/#paths-object) field, a [components](https://swagger.io/specification/#oas-components) field or a [webhooks](https://swagger.io/specification/#oas-webhooks) field. An OpenAPI document uses and conforms to the OpenAPI Specification.
## Path Templating 
Path templating involves using template expressions, enclosed within curly braces ({}), within a URL path to indicate replaceable sections using path parameters.

Each template expression in the path must align with a path parameter included in the Path Item or its Operations. However, if the Path Item is empty due to constraints like ACL, matching path parameters are not obligatory.

The values for these path parameters must not include unescaped characters specified by RFC3986, such as forward slashes (/), question marks (?), or hashes (#).

## Media Types
Media type definitions are spread across several resources. The media type definitions should be in compliance with [RFC6838](https://tools.ietf.org/html/rfc6838).

Some examples of possible media type definitions:

      text/plain; charset=utf-8
      application/json
      application/vnd.github+json
      application/vnd.github.v3+json
      application/vnd.github.v3.raw+json
      application/vnd.github.v3.text+json
      application/vnd.github.v3.html+json
      application/vnd.github.v3.full+json
      application/vnd.github.v3.diff
      application/vnd.github.v3.patch

# Specification
## Format
An OpenAPI document that conforms to the OpenAPI Specification is itself a JSON object. 
For example, an array value which is a field:

    {
       "field": [ 1, 2, 3 ]
    }

**Warning! All field names in the specification are case sensitive.**

The schema exposes two types of fields: Fixed fields, which have a declared name, and Patterned fields, which declare a regex pattern for the field name.

It is recommended that the root OpenAPI document be named: `openapi.json` or `openapi.yaml`.

## Data Types




| type       | format   | Comments  |
|---------------|----------------|----------|
| `integer`|  `int32`|  signed 32 bits  |  
| `integer`|  `int64`|  signed 64 bits (long)  |  
| `number`|  `float`|    |  
| `number`|  `double`|    | 
| `string`|  `password`|   A hint to UIs to obscure input. |   

## OpenAPI Object
This is the root object of the [OpenAPI document](https://swagger.io/specification/#openapi-document).



| Field Name| Type| Description|
|---------------|----------------|----------|
||||
||||













