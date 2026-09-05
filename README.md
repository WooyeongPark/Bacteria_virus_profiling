# Bacteria_virus_profiling


Here is directory for bacteriophage profiling method.
Currently, Virus profiled with VLP enrichment method or WMS sequencing with using barcode at lond DNA. But, this methodology have limitation that add one of specific culture method before processing(need edit). In addition, currently virus WMS profiling is virus bin mapping method. But, this database(specifically, *virus gold db*) not have virus species enough.

So, we need to not have preprocessing at before processing data, and need more high quality of virus assembly genomm bins.

Here, we are using **BAQLaVa**. This tool profiled virus with BaqLaVa database. BaqLava database have two of database type. First, Virus gold database. Second, Virus metagenome assembly database. BAQLaVa profiled using database that sum of these database.

BAQLaVa make a virus genome bins(VGBs) at using Bowtie2. Additional methodology can read at BAQLaVa github profile.

So, this repository aims to provide a methodology for producing a virus feature table using BAQLaVa and for downstream analyses based on that feature table.
