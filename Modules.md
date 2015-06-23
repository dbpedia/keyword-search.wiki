This projects works on improvised spreading activation mechanism which we call color spreading activation mechanism to make it more scalable and adaptive.

Following is the Module diagram followed by a brief explanation about these modules and their working:

![Module Diagram for Keyword-Search](https://f4ceca6c-a-62cb3a1a-s-sites.googlegroups.com/site/dbpediaimages/dbpediawiki/keywordsearch.jpeg?attachauth=ANoY7cqZMXfTaKPERYYm7_yU2J5t2Ch4MIUu-UvVcq51DOXyyDvZkmkz2yKeQWArqIPjhvHvfYdEyru3uhPtRkSibncqxDYwzzvfEA4Vb_WFUo3aKP9otG8KR67Bd8I7jTEXFDarSOnsEriB5nY1KqLMwPO_J0TMSB4eheA64GGyfziUEG8iRFltajpAVgGrmK9ZLMxiRFbKpjmM0XmO8uq0KDA3lG-Hv_pWzvm1I3RidKN0FGuGiBU%3D&attredirects=0)

* User-Interface (UI): The UI is a client side application that will take just a query as a string from the user and then retrieve the results for that query. It communicates with other modules through query strings only.

* N-Gram Generator: This module creates a N-Gram hierarchy out of the query inserted by the user in UI. This hierarchy is very important as it allows us to check for each and every possible combination of words in the UI query making the system more reliable and efficient. Following diagram shows how the hierarchy is formed for the query "birthplace bill gates wife".

![NGram hierarchy for the query "birthplace bill gates wife"](https://sites.google.com/site/dbpediaimages/_/rsrc/1427476828842/home/Untitled.png)

* Importer: This consists of further submodules of Apache Jena and Neo4j. This module deals with starting of graph database(gdb) server, managing it and creation of nodes in that gdb from the specified rdf files in turtle format. Jena handles the rdf files and provide triples to the Neo4j which then creates nodes out of those triples. It interacts with other packages through only rdf filenames and the gdb service that it has started.

* Indexer: This is one of the most important module of this project because this is responsible to make it scalable. Indexer is used to index the dictionaries provided by DBpedia and labeling them. It is also responsible for performing search queries on this indexed data from the n-gram hierarchy generated and return the results in the form of list of mappings.

* Propagator: Propagator further contains two submodules:
  1. Initializer: Initializer as the name suggests, performs the task of activating the initial nodes generated from the mappings for the input query. It sets the activations scores and colors in the form of intervals for those nodes and make it ready for propagation in next step.
  2. Propagator: This is where all magic happens. Propagator spreads the activations scores and the colors set off by initializer on the whole graph database of resources until the spreading diminishes and return the final list in descending order of relevance.

