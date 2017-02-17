##Documentation

Javadoc is [here](https://pgdurand.github.io/Hyper-Graph-Explorer/api/).

Hyper-Graph Query Language (HQL) is defined [here](https://github.com/pgdurand/Hyper-Graph-Explorer/tree/master/doc).

##HGE: a concrete example

HGE was primarily designed to handle bioinformatics data, and you can find a fully working example in the [BGraphTest](https://github.com/pgdurand/Bioinformatics-Filter-Engine/blob/master/src/test/BGraphTest.java) snippet taken from the [Bioinformatics-Filter-Engine](https://github.com/pgdurand/Bioinformatics-Filter-Engine/) project.

That example illustrates:

* the implementation of a Graph Data Model describing concrete data (here a [BLAST](https://www.ncbi.nlm.nih.gov/books/NBK153387/) result)
* the implementation of a Graph that wraps a BLAST result
* the use of GQL (presented below) to filter BLAST data with some constraints