Accurator is a crowdsourcing framework, allowing users to contribute their expert knowledge to cultural heritage collections. Accurator runs on top of the [Cliopatria triple store](https://github.com/ClioPatria/ClioPatria). Having all data modelled according to the [Linked Data principles](http://www.w3.org/DesignIssues/LinkedData.html) and making the system localisable are key design choices in the development of the system.

## System overview
The code in this repository is structured as a [cpack](http://cliopatria.swi-prolog.org/cpack_home) with the following folders containing relevant code:

* `api` - contains a Prolog file with api definitions
* `lib` - Prolog files for backend functionality needed by the api
* `rdf` - RDF data files with schema definitions, interface labels and domain definitions
  * `domain` - folder containing files for various domains
* `web` - hosted files
  * `css` - Bootstrap css and Accurator css files
  * `html` - static html pages
  * `img` - logo, flags and background images
  * `js` - Bootstrap, JQuery and JavaScript files per page for front end logic

## Dependencies
Accurator depends on other cpacks for the following functionality:

* [annotation_service](https://github.com/jrvosse/annotation_service) - api for saving annotations
* [autocompletion](https://github.com/jrvosse/autocompletion) - providing autocompletion functionality in the annotation templates
* [cluster_search](https://github.com/rasvaan/cluster_search) - search and recommendation algorithm
* [cluster_search_ui](https://github.com/rasvaan/cluster_search_ui) - front end functionality for search and recommendation
* [image_annotation](https://github.com/jrvosse/image_annotation) - generating the annotation page using annotation templates
* [media_cache](https://github.com/ClioPatria/media_cache/graphs/contributors) - caches images from remote servers and resizes when necessary
* [versioned_graph](https://github.com/jrvosse/versioned_graph) - stores the annotation made in a git repository

## Wiki pages
In this Wiki we explain the following topics:

* [Setup](https://github.com/rasvaan/accurator/wiki/1.-Setup) - how to setup your own Accurator instance
* [Collection data](https://github.com/rasvaan/accurator/wiki/2.-Collection-data) - how to load collection data and select a subset for annotation
* [Taxonomies](https://github.com/rasvaan/accurator/wiki/3.-Taxonomies) - how to leverage a taxonomic structure in the annotation process
* [Domains](https://github.com/rasvaan/accurator/wiki/4.-Domains) - how to setup your own annotation domain
* [Interface adaption](https://github.com/rasvaan/accurator/wiki/5.-Interface-adaption) - define what to ask your user and adapt the interface to the domain
* [Locale](https://github.com/rasvaan/accurator/wiki/6.-Locale) - translate the Accurator interface