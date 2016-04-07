# Queries with the Command Line Interface

The MSBWT stores genomic strings (i.e. reads) in a compressed format that enables fast searches for arbitrary patterns within those strings.  In general, we are interested not only in the presence of a particular pattern but also the frequency at which that pattern occurs within the dataset.  Here we describe two ways to search for one or more patterns and retrieve the pattern frequency using the _msbwt_ command line interface.

### Single Query

We call a single _k_-length pattern a _k_-mer.  The command line can be used to search for a single _k_-mer pattern (such as "ACGGACAT") with the following command:

    msbwt query /path/to/bwt/directory ACGGACAT

This alone will return a single numerical value indicating the number of times that pattern occurs within the dataset.  Using the '--dump-seqs' (or '-d') option will tell the program to also dump all strings that contain the pattern and a unique string ID number associated with that string.  For example, using the above command may give a result like follows:

    GACGGACAT,10
    ACGGACATA,3

Each of the above strings contains the _k_-mer pattern at least once.

### Mass Query

Multiple _k_-mer patterns can be searched for with one call to the _msbwt_ command line interface.  Given a file ("kmers.csv") with one pattern per line:

    AAAA
    ACGT
    ACCC

Use the following command to retrieve the frequency of each _k_-mer pattern and its reverse-complement:

    msbwt massquery --rev-comp /path/to/bwt/directory kmers.csv kmerFreq.csv

Here is an example of the information contained in our output file ("kmerFreq.csv") after running the above command:

    k-mer,counts,revCompCounts
    AAAA,125,837
    ACGT,454,454
    ACCC,230,641

The output indicates that the _k_-mer "AAAA" occurs 125 times in the strings contained in our MSBWT.  Additionally, the reverse complement ("TTTT") occurs 837 times in the string contained in our MSBWT.