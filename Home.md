# Drupal 8 REST API Information and Setup Advice

## Important Links

[RESTful Web Services API overview](https://www.drupal.org/docs/8/api/restful-web-services-api/restful-web-services-api-overview) - Overview of REST API features in Drupal 8

[Getting started: REST configuration & REST request fundamentals](https://www.drupal.org/docs/8/core/modules/rest/1-getting-started-rest-configuration-rest-request-fundamentals) - Examples for the various API calls you will make to Drupal

These pages contain the fundamentals of using the REST API features in Drupal.  

## Setup Philosophy

1. Drupal stores the structure and content, allowing REST API calls to be heavily cached
2. Frontend interfaces provide additional processing and implementations of features based on content
3. Reproducing core Drupal features in REST API can allow for an easier transition from Headless Drupal back to a traditional setup in the future. Example: Using Taxonomy and a custom REST API call for the Main Menu instead of the core Drupal Menu system

Users will no longer directly interact with Drupal, so many additional modules can be uninstalled and Drupal can have additional security measures in place.

In general the setup doesn't look much different than a normal Drupal site.

## Important Modules

[REST UI](https://www.drupal.org/project/restui) - Enable Admin dashboard for REST API features in Drupal. Enable REST API calls (Core and Custom) and setup Authentication protocols

[Reference value pair](https://www.drupal.org/project/reference_value_pair) - Creates a new field that combines Entity Reference and Text fields. Useful for referencing an entity and storing additional information used by the Frontend Interfaces

## REST API Call Differences

There are 3 types of REST API calls:

1. **Core API calls** - these are the built-in API calls available in Drupal 8. You will use these for various tasks such as logging in and creating / modifying / deleting entities
2. **Views based API calls** - the REST export display allows you to setup REST API calls directly in Views. The "Node Export Array" custom field provided by the rest_extras module can provide a complete Node object with additional processing performed as a custom field that can be used in various Views. Authentication can be set per View. This can be extremely useful for setting up simple API calls that don't need any additional code to work
3. **Custom REST API calls** - these are completely custom API calls that are very useful when you are wanting a specific structure for the data. The rest_extras module shows an example for the Main Menu that will create a JSON object of the menu that contains the proper Parent / Child structure that can easily be used as a drop down or any other menu style


# Triage Setup Overview

This overview will describe how the Triage system is setup and may be helpful to show how content and features are structured. Triage uses a combination of Taxonomy, Nodes, and Fields to store the information and the Frontend interface uses user input to show the appropriate content.

## General Triage Overview

Triage allows users to choose the appropriate area of interest for their legal issue. Additional Status information is also collected from the user, and will affect which content is displayed to the user. Drupal provides the content of the Triage while the Frontend interface is in charge of collecting the user input and displaying the results

## Drupal Setup

### Taxonomy

**Triage Status** - Stores the user questions that should be asked during Triage. Example status: I am age 60 or over.

**Triage** - Stores the Triage Tree the user will use to narrow down their legal issue. Reference value pair field is used to store the content that should be shown, and the Text value for the field is used to store any conditions that must be met before the content can be shown. Conditions can also include County and City locations. User input is collected by the Frontend Interface and processed there.

### Nodes

**Triage Entry** - Specific node type used exclusively in the Triage. Excluded from normal site search indexing

Triage is able to reference any content type on the site. Frontend Interface is in charge of properly displaying the content on the Triage Results page.

### API Calls

A Custom REST API call is used to deliver the entire Triage setup to the Frontend Interface. The call contains:
* Triage Status questions in English / Spanish
* Complete Triage Tree and Content references in English / Spanish

Location information (County / Cities / Zip codes) is stored in JSON files and not sent as an API call to the Interfaces. [US cities and zipcodes](https://github.com/tataencu/us_cities)

