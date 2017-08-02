# Less is More: How to combine open modification searches with clustering using MaRaCluster and MODa
## Prerequisites
* [Java runtime environment (JRE)](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html)
* [MaRaCluster](https://github.com/statisticalbiotechnology/maracluster/releases)
* [MS-GF+](https://github.com/sangtaekim/msgfplus/releases)
* [Percolator + converters](https://github.com/percolator/percolator/releases)
* [MODa](https://prix.hanyang.ac.kr/download/moda.jsp) (provided separately to skip the registration step)
* [Python 2 or 3](https://www.python.org/downloads/) (no additional packages required)

## Getting started

MaRaCluster [(The&Käll, 2016)](http://pubs.acs.org/doi/full/10.1021/acs.jproteome.5b00749) is an algorithm that identifies recurring spectra across several runs. In this workshop, we will use this tool to find spectra that are consistently not identified by regular search engines and could, for example, point us to post translational modifications or even unannotated peptides and proteins.

We will be analyzing data from a study on bladder cancer [(Latosinska et al., 2015)](http://europepmc.org/abstract/MED/26331617), for which RAW data is publicly available through the [PRIDE repository](https://www.ebi.ac.uk/pride/archive/projects/PXD002170). To save you some time, we have already converted the RAW files into the `ms2` file format, using [msconvert](http://proteowizard.sourceforge.net/downloads.shtml), and assigned accurate precursor masses to these ms2 spectra, using [Dinosaur](https://github.com/fickludd/dinosaur).

1. Create a folder to store all the files for this workshop, named `maracluster_workshop`.

2. Download the files `Latosinska_pTa_LFQ_ms2.zip` and `Latosinska_pT2+_LFQ_ms2.zip` containing the ms2 files from this [repository](https://app.box.com/s/xqez1gnvikfbzmofbksmjk6sj63ym3ct). Unzip the files into a new subfolder, named `maracluster_workshop/ms2`. 

## Running MaRaCluster

3. MaRaCluster takes a list of spectra files, one per line, as input. So, first, we create a plain text file, `file_list.txt`, with the paths to the 8 ms2 files you just unzipped (both absolute and relative paths work), e.g.:
    ```
    ms2/3_pTa_LFQ.ms2
    ms2/9_pT2+_LFQ.ms2
    ms2/11_pTa_LFQ.ms2
    ms2/12_pT2+_LFQ.ms2
    ms2/15_pT2+_LFQ.ms2
    ms2/16_pTa_LFQ.ms2
    ms2/17_pT2+_LFQ.ms2
    ms2/19_pTa_LFQ.ms2
    ```

4. Now it's time to run MaRaCluster, e.g.:
    ```
    maracluster batch -b file_list.txt -f clusters -a Latosinska_LFQ -t -10 -c -10
    ```
    This will take a few minutes (5-10 minutes, depending on the number of available cores). While this is running, you can read the explanations for the `-t` and `-c` flags, as well as other available command line arguments, by running `maracluster -h` in a separate window.

The output of MaRaCluster is a tab separated file, `Latosinska_LFQ.clusters_p10.tsv`. It contains the file name in the first column and the scan index/number in the second column, where the clusters are separated by empty lines. Feel free to explore this file in a spreadsheet editor or through a command line viewer. 

5. We can use this input to construct consensus spectra for our clusters, e.g.:
    ```
    maracluster consensus -S -l clusters/Latosinska_LFQ.clusters_p10.tsv -f consensus -o consensus/Latosinska_LFQ_consensus.mgf -M 6
    ```
    Here we have chosen the mgf file standard as output format, as this integrates nicely with the search engines we will use later.

## Running MS-GF+

MS-GF+ [(Kim et al., 2008)](http://pubs.acs.org/doi/full/10.1021/pr8001244) is an algorithm that matches peptides to spectra, creating Peptide-Spectrum Matches (PSMs).

6. Download the FASTA file `swissprot_human_151112.with_contaminants.revCat.fasta` to your working directory. This file contains a curated list of human protein sequences, together with common contaminants, as well as decoy protein sequences which can be recognized by their prefix `XXX_`.

7. Run MS-GF+ with the command line parameters `-addFeatures 1`, to add the extra features for Percolator, e.g.:
    ```
    java -Xmx8000M -jar MSGFPlus.jar -s consensus/Latosinska_LFQ_consensus.part1.mgf -d swissprot_human_151112.with_contaminants.revCat.fasta -inst 1 -addFeatures 1
    ```
    This might take a while (10-20 minutes, depending on the number of available cores). While this is running, you can attempt to estimate how long it would have taken to search all the original spectra separately (Hint: count the number of lines starting with an `Z` in the original ms2 files and compare it to the number of spectra that MS-GF+ reports for the file with consensus spectra).

## Running Percolator

Percolator [(Käll et al., 2007)](http://www.nature.com/nmeth/journal/v4/n11/abs/nmeth1113.html) is a post processing algorithm that rescores the PSMs from a range of search engines and assigns accurate statistics to the PSMs.

8. We first have to convert the MS-GF+ `mzid` file format into a tab delimited format that Percolator can process, e.g.:
    ```
    msgf2pin -o consensus/Latosinska_LFQ_consensus.tab -P XXX_ consensus/Latosinska_LFQ_consensus.part1.mzid
    ```

9. Now we can run percolator, e.g.:
    ```
    percolator consensus/Latosinska_LFQ_consensus.tab -U -m consensus/Latosinska_LFQ_consensus.psms.tsv -r consensus/Latosinska_LFQ_consensus.peptides.tsv -l consensus/Latosinska_LFQ_consensus.proteins.tsv
    ```

Percolator outputs several tab separated files, `Latosinska_LFQ_consensus.psms.tsv`, containing a list of PSMs, together with a q-value. Typically, we only accept PSMs with a q-value below 0.01, which corresponds to an expectation that 1% of the filtered PSMs are false.

## Exploring the search results

So far, we have gained useful information regarding which spectra, peptides and proteins were identified. However, there still remains a significant set of spectra for which we still do not have an identification. We have provided some python scripts to analyse this set more closely:

10. Run the python script `identification_stats.py` to match the clusters to their respective search engine identifications, e.g.:
    ```
    python identification_stats.py --clusters clusters/Latosinska_LFQ.clusters_p10.tsv --identifications consensus/Latosinska_LFQ_consensus.psms.tsv --outfile consensus/Latosinska_LFQ_consensus.identifications.tsv
    ```

The script outputs a tab delimited file, `Latosinska_LFQ_consensus.identifications.tsv`, where the clusters with their identification are given, sorted by size. You will notice that a majority of the large clusters have an identification, but that there are still a significant number of clusters, some with more than 100 spectra, that remain unidentified.

## Running MODa

A possible explanation for the failure to identify these spectra, is that they contain one or more post translational modifications. However, we do not know beforehand which modifications are present. Simply adding a large number of known modifications to the search procedure would significantly increase the search space, increasing both runtime as well as the likelihood of obtaining false positives and negatives.

MODa [(Na et al., 2011)](http://www.mcponline.org/content/11/4/M111.010199.full) attempts to circumvents this issue by dynamically fitting modifications to spectra based on database peptides, resulting in a so called _open modification search_. This algorithm is much faster than applying the naive technique of searching for all known modifications, but still significantly slower than traditional database search engines, such as MS-GF+.

11. Using the python script `extract_unidentified_spectra.py`, extract the consensus spectra for unidentified clusters with more than 70 spectra, e.g.:
    ```
    python extract_unidentified_spectra.py --spectra consensus/Latosinska_LFQ_consensus.part1.mgf --identifications consensus/Latosinska_LFQ_consensus.identifications.tsv --outfile consensus/Latosinska_LFQ_consensus.filtered.mgf --minsize 70
    ```
    This might take a few minutes, which you can again use to calculate how long it would take to search all the original spectra, or even just all the consensus spectra.

12. Download the sample MODa parameter file `params.moda`, open it in a text editor and fill in the file with filtered spectra in the `Spectra=` field, and the previously downloaded FASTA file in the `Fasta=` field. Then run MODa, e.g.:
    ```
    java -Xmx8000M -jar moda_v1.51.jar -i params.moda -o consensus/Latosinska_LFQ_consensus.moda.psms.tsv
    ```

You can explore the MODa output, `Latosinska_LFQ_consensus.moda.psms.tsv`, and check if MODa found modified peptides matching some of the large unidentified clusters. _Hint: you can find the consensus_scannr in the last column of the spectrum identifier line in the MODa output_. Verify that the modification masses make sense by looking them up in the [unimod database](http://www.unimod.org/modifications_list.php?) (login as guest). 

## Ideas for follow-up investigations

* run MODa on more (e.g. smaller) unidentified clusters
* run some type of statistical analysis tool, such as Percolator, on the MODa results to control the quality of the hits.
* run de novo search algorithms, e.g. [PepNovo+](http://proteomics.ucsd.edu/Software/PepNovo/), [Novor](https://www.rapidnovor.com/download/) or [PNovo+](http://pfind.ict.ac.cn/software/pNovo/), on the clusters that MODa still could not identify.

## Some useful UNIX oneliner commands to analyze MODa results
* To list all modifications with a MODa assigned probability greater than 0.9 use:
    ```
cat consensus/Latosinska_LFQ_consensus.moda.psms.tsv | grep -E $'\t(1\.0|0\.9)'
    ```
* To list the proteins they map to, run:
    ```
cat consensus/Latosinska_LFQ_consensus.moda.psms.tsv | grep -E $'\t(1\.0|0\.9)' | cut -f 6 | sort | uniq -c | sort -rn | gawk '{print $2}' | xargs -I pat grep pat -m 1 scripts/swissprot_human_151112.with_contaminants.revCat.fasta 
    ```

