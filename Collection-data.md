Accurator works well with image collections defined using RDF metadata. Below are instructions on how to load a collection on the server and how to select form a loaded collection a subset of images you would like to be annotated.
 
## Load collection data ##

Create a folder for the rdf data:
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
