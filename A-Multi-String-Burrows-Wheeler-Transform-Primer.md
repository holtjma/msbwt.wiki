### What is a Multi-String Burrows-Wheeler Transform?

A Burrows-Wheeler Transform (**BWT**) is a permutation of the characters in a string with some interesting properties:

1. The BWT is a reversible permutation of a single string that enables compression through run-length encoding ([Burrows and Wheeler, 1994](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.37.6774)).
2. The BWT _implicitly_ represents a **suffix array** .  Suffix arrays store the lexicographic order of every suffix in a single string.  This enables searching the string for arbitrary patterns in O(_N_*log(_N_)) time for a string of length _N_ ([Abouelhodaa, Kurtzb, and Ohlebusch, 2004](http://www.sciencedirect.com/science/article/pii/S1570866703000650)).
2. An auxiliary data structure called the **FM-index** can be built for a BWT in linear time.  This data structure enables arbitrary searches for _k_-length patterns (_k_-mers) in O(_k_) time ([Ferragina and Manzini, 2000](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=892127&tag=1)).

In its most general form, the Multi-String Burrows-Wheeler Transform (**MSBWT**) is a variant of the Burrows-Wheeler Transform (**BWT**) that allows for a string collection as opposed to a single string.  All of the properties regarding compression and query capability that applied to a BWT are adapted to still work for a MSBWT.  The end result is a representation of string collection that is compressed and searchable.

### How does this apply to bioinformatics?

Given a sequencing dataset, we treat each read as a string in a string collection.  By building the MSBWT of this string collection, we obtain a compressed, lossless representation of the dataset that can be quickly searched for arbitrary length patterns.  Thus the problem shifts to identifying meaningful patterns with a genomic sequencing context.  Here is a list of the core benefits from using an MSBWT:

1. Data-centered approach - all strings are encoded in the MSBWT; there is no loss of string information and the entire original string collection can be retrieved from the MSBWT if necessary
2. Compression - once encoded in a MSBWT, run-length encoding can be used to reduce the size of the MSBWT; compressing the MSBWT does not interfere with query capabilities (in practice, compression actually tends to speed up the search speeds)
3. Arbitrary pattern searches - after building the MSBWT and FM-index, **any pattern of any length** can be searched for; in other words, the MSBWT and FM-index are not fixed to a particular pattern length as some other _k_-mer based methods are
4. Read extraction - given the results from a particular pattern search, the MSBWT can be used to retrieve all reads that contain that particular pattern; this enables many different types of tools centered around direct access to sequencing data 

Additionally, here is a list of published applications of the MSBWT to bioinformatics:

1. _De novo_ assembly - using _k_-mer frequencies from an FM-index to build a graphical representation of the data and then assemble it into longer contigs ([Simpson and Durbin, 2010](https://bioinformatics.oxfordjournals.org/content/26/12/i367.full))
1. Splice junction detection - by comparing the _k_-mer frequencies in a DNA dataset v. an RNA datasets, one can identify candidate _k_-mer patterns that might be indicative of splice junctions ([Cox et al, 2012](http://link.springer.com/chapter/10.1007/978-3-642-33122-0_17))
1. Short-read correction - using the MSBWT _k_-mer frequencies to correct errors in DNA-seq ([Greenstein, Holt, and McMillan, 2015](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=7359662&tag=1))