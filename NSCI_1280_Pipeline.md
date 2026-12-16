

# NSCI 1280

## Pipeline


(1) retrieve raw reads from ncbi	**sra toolkit** https://github.com/ncbi/sra-tools/wiki/01.-Downloading-SRA-Toolkit

(2) check read quality	**longqc**	https://github.com/yfukasawa/LongQC

(3) count kmers	**kmc**	https://github.com/refresh-bio/KMC

(4) de-novo genome assembly	**hifiasm**	https://github.com/chhylp123/hifiasm?tab=readme-ov-file

(5) pull mito genome	**mitohifi**	https://github.com/marcelauliano/MitoHiFi#2-installation

(6) assess genome completeness	**BUSCO**	https://busco.ezlab.org/busco_userguide.html#getting-started

(7) assess genome contamination	**BlobTools2**	https://blobtoolkit.genomehubs.org/install/

(8) annotate repeat elements	**repeatmodeler**	https://github.com/Dfam-consortium/RepeatModeler

(9) mask repeat elements	**repeatmasker**	https://www.repeatmasker.org/RMDownload.html
structural annotation

(10) structural annotation	**Braker3**	https://github.com/Gaius-Augustus/BRAKER#installation

(11) structural annotation	**Helixer**	https://github.com/usadellab/Helixer#installation

(12) functional annotation	**eggNOGmapper**	https://github.com/eggnogdb/eggnog-mapper

(13) functional annotation  **BLAST**   https://www.ncbi.nlm.nih.gov/books/NBK569861/

(14) ortholog assessment    **Orthofinder** https://github.com/OrthoFinder/OrthoFinder#installation

(15) phylogenetic tree building **iqtree**  https://iqtree.github.io/#download



### notes

+ blobtools2 was difficult to get install correctly on UF HPC (according to Ivee)

+ installing repeatmodeler and repeatmasker may be challenging. possibly use TE tools container? https://github.com/Dfam-consortium/TETools
see old advice from darren card: https://darencard.net/blog/2022-10-13-install-repeat-modeler-masker/ 

+ braker3 has been updated to braker4, which is a rewrite in Snakemake https://github.com/Gaius-Augustus/BRAKER4

+ students could download and use iqtree locally because we will be working with very small data sets; alternately just use trees from orthofinder
