Accurator works well with image collections defined using RDF metadata. Below are instructions on how to load a collection on the server and how to select form a loaded collection a subset of images you would like to be annotated.
 
## Load collection data ##

Continuing from the [Setup](https://github.com/rasvaan/accurator/wiki/Setup) example we create a folder for the rdf data:
```bash
$ cd ..
$ ls
  ClioPatria  accurator
$ mkdir rdf
$ cd rdf
```

Clone a repository with RDF and a void file describing the data and load the data after starting the server. Here we download [UBVU](http://ub.vu.nl/nl/index.asp) collection data:
```bash
$ git clone https://github.com/LaraHack/ubvu_bibles
$ cd ..
$ ./run.pl
?- use_module(library(semweb/rdf_library)).
?- rdf_attach_library('../rdf/ubvu_bibles/').
?- rdf_list_library.
?- rdf_load_library('UBVU-bibles',[]).
```

## Create annotation subset ##
Often only a subset of a collection should be included in an annotation campaign. Accurator caters for this functionality by providing the option to specify annotation targets, were the target is defined as an RDF type in the triple store. Accurator provides a number of options to identify targets, using code in subset_selection.pl:

* target_graph - make all the images in the specified graph targets
* text_contains_label - retrieves a set of labels from a taxonomy and scans the descriptions of images for the presence of these labels. If a label is present, the image is tagged with the concept and targeted for annotation
* target_prefix - target images which have a subject with the specified prefix
* target_iconclass_code - target images that have the specified Iconclass code as subject, or a concept below the Iconclass code

To target the UBVU image in the collection graph you just loaded with the type 'http://accurator.nl/bible#Target' you can execute the following code:

```bash
target_graph('http://accurator.nl/bible#Target', 'http://accurator.nl/bible#Campaign','http://purl.org/collections/nl/ubvu/ubvu_bibles.ttl').
```

The specified target (in this case http://accurator.nl/bible#Target) can later be used for the specification of a annotation domain. See Taxonomies to continue with loading a taxonomy which can be used in the annotation process.