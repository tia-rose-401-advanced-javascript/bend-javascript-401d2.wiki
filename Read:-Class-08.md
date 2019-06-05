SQL vs noSQL
  * SQL
     * relational = tables
     * uses SQL to define and manipulate the data
     * good for complex query intensive environment
     * vertically scalable; manage increasing loan by increasing CPU, RAM, SSD, etc  
     * What answers do I have? 
  * noSQL
     * collection of key value pairs, documents, graph database
     * better for hierarchical data storage
     * horizontally scalable; add more servers 
     * What questions do I have? 
 * noSQL Data Modeling
   * Denormalization - Copying the same data into multiple documents or tables in order to simplify/optimize query processing
   * Application Side Joins - rarely supported by noSQL
   * Dimensionality Reduction - a technique that allows one to map multidimensional data to a key-value model
   * Index Table - allows us to take advantage of indexes in stores that do not support indexes internally.
      * Most important is the BigTable-style database
   * Invert Search - Direct Aggregation -  use an index to find data that meets a criteria, but aggregates data using original representation.
   * Materialized Paths -  a technique that helps to avoid recursive traversals of tree-like structures
   * Nested Sets - mostly used in relational databases, but also useful to key-value stores and document database