An indexing service is a pivotal piece of the **Umbraco.Elasticsearch** puzzle.  As a key aim is to put you (the application developer) in total control of how your index to created, built and searched it is necessary that Umbraco.Elasticsearch calls out to you when it is iterating through nodes to index.

An index service describes the relationship between an Umbraco document type (Content Type) and an Elasticsearch document model.  It provides us with the logic to determine whether a particular node should be indexed, and if so, how it is indexed.  

There are 2 specific types of indexing services, one is defined for dealing with content nodes, the other specific to media nodes, while they both share very similar functions, they work on different underlying Umbraco types (IContent and IMedia).

