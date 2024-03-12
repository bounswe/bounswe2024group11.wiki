# Introduction
Wikidata, a project of the Wikimedia Foundation, serves as a centralized database for structured data that powers Wikipedia and its sister projects.

> Wikidata is a free and open knowledge base that can be read and edited by both humans and machines.

> Wikidata acts as central storage for the structured data of its Wikimedia sister projects including Wikipedia, Wikivoyage, Wiktionary, Wikisource, and others.

WikiData's powerful Application Programming Interface (API), grants developers the ability to programmatically access, query, and contribute to the vast wealth of knowledge stored within WikiData. 


# Getting Started

To use WikiData API, first, you need to set up your [authentication](https://www.wikidata.org/wiki/Wikidata:REST_API/Authentication).

Once you have obtained your API credentials, you're ready to start making requests to the WikiData API by following the [OpenAPI Swagger documentation of Wikibase](https://doc.wikimedia.org/Wikibase/master/js/rest-api/).

Depending on your programming environment, you may need to install additional libraries or packages to facilitate HTTP requests. Consult the documentation for your chosen programming language or framework for specific instructions on how to install and use it.

[An example set up & implementation in Python](https://www.youtube.com/watch?v=8bIsjmfMQxg)


<!--# Authentication

TBD-->

<!--# Endpoints-->

<!--# Querying Data-->

<!--# Data Manipulation-->

# Rate Limiting and Quotas

Some actions of the API can be rate limited.

> Normally if your account has the noratelimit right (e.g. Is in the Bot or Admin group)

<img width="900" alt="Screenshot 2024-03-11 at 16 57 42" src="https://github.com/bounswe/bounswe2024group11/assets/72305188/c57cf21e-e2c9-4c47-96c6-4dc3a083f2e4">

[More information about API rate limits](https://www.mediawiki.org/wiki/API:Ratelimit)

# Error Handling

The Wikibase REST API throws informative error messages. For details visit [here.] (https://doc.wikimedia.org/Wikibase/master/js/rest-api/#/sitelinks/getSitelinks)

> API users who have set the [bot flag](https://www.mediawiki.org/wiki/Special:MyLanguage/Manual:Bots#The_%22bot%22_flag) and receive a 403 (rest-write-denied) error likely lack the [bot user right](https://www.mediawiki.org/wiki/Special:MyLanguage/Manual:Bots#The_%22bot%22_user_right).

# Advanced Topics

Some advanced topics found:
- Revision History
- Edit Summaries
- Data import & Data export
- Caching
- Geospatial Data Support (with GeoSPARQL Queries)
- Language-Based Queries

<!--# Sample Code-->


# Sources:

## Tutorials:

- [How to use Wikidata API using Python requests module.](https://www.youtube.com/watch?v=6L6LkDd3gTs&ab_channel=LearnTechTrends)
- [Defining things using "The awesome Wikidata API"](https://www.youtube.com/watch?v=j5KwP4ifHWs&ab_channel=IndianPythonista)
- https://agg-shashank.medium.com/an-introduction-to-using-wikidata-apis-a678ee6d2968
- https://www.markhneedham.com/blog/2020/01/29/newbie-guide-querying-wikidata/
- https://www.jcchouinard.com/wikidata-api-python/
- https://www.jcchouinard.com/wikipedia-api/

## Documentations:

- https://doc.wikimedia.org/Wikibase/master/php/repo_rest-api_README.html
- https://www.mediawiki.org/wiki/API:Main_page

## Example projects:

<!-- - -->

## General:
- [Wikidata Query Service](https://query.wikidata.org/)

***

- https://www.wikidata.org/wiki/Wikidata:REST_API#How_to_use_the_API
- https://doc.wikimedia.org/Wikibase/master/js/rest-api/
- https://www.wikidata.org/wiki/Wikidata:Data_access
- https://www.wikidata.org/wiki/Wikidata:Tools/For_programmers
- https://www.mediawiki.org/wiki/Manual:Pywikibot
- https://agg-shashank.medium.com/an-introduction-to-using-wikidata-apis-a678ee6d2968
- https://www.jcchouinard.com/wikidata-api-python/
- https://doc.wikimedia.org/Wikibase/master/js/rest-api/#/
- https://www.wikidata.org/wiki/Wikidata:Data_access
- https://www.wikidata.org/wiki/Wikidata:Main_Page
- https://stackoverflow.com/questions/31266398/getting-readable-results-from-wikidata
- https://www.wikidata.org/wiki/Wikidata:REST_API
- https://www.wikidata.org/wiki/Wikidata:REST_API/Authentication
- https://github.com/topics/wikidata-api (we can select some of the project topics)
- https://www.mediawiki.org/wiki/Wikidata_Toolkit
- https://www.wikidata.org/wiki/Wikidata:Stable_Interface_Policy
- https://swagger.io/specification/#versions
- https://www.wikidata.org/wiki/Wikidata:REST_API/Comparison
- https://github.com/connorshea/wikidatum
- https://github.com/internetarchive/wikibase-patcher
- https://pypi.org/project/wikibase-rest-api-client/
- https://en.wikipedia.org/wiki/OpenAPI_Specification
- https://en.wikipedia.org/wiki/REST
- https://en.wikipedia.org/wiki/OpenAPI_Specification