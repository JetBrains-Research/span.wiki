Semi-supervised peak calling example
=====================================
This document contains description of the semi-supervised peak calling method together with test dataset.

Semi-supervised algorithm consists of the following steps:

1) Fit unsupervised SPAN statistical data model
2) Upload signal visualization files to JBR
3) Create manual markup
4) Upload SPAN model directly into JBR session
5) Perform supervised learning procedure

Required files:

1) [GSM1102793_CD14_H3K4me1_hg19.bam](http://artyomovlab.wustl.edu/publications/supp_materials/4Oleg/span/GSM1102793_CD14_H3K4me1_hg19.bam)
   Histone [H3K4me1](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM1102793) ChIP-Seq of CD14 Primary Cells
2) [GSM1102807_CD14_input_hg19.bam](http://artyomovlab.wustl.edu/publications/supp_materials/4Oleg/span/GSM1102807_CD14_input_hg19.bam)
   ChIP-Seq [Input](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM1102807) of CD14 Primary Cells
3) [hg19.chrom.sizes](http://hgdownload.cse.ucsc.edu/goldenpath/hg19/bigZips/hg19.chrom.sizes) UCSC genome file for
   hg19.
4) [GSM1102793_CD14_H3K4me1_hg19.bw](http://artyomovlab.wustl.edu/publications/supp_materials/4Oleg/span/GSM1102793_CD14_H3K4me1_hg19.bw)
   signal visualization file

Both BAM files were aligned to hg19 human genome reference and limited to chromosome `15`.

Additional files:

1) [GSM1102793_CD14_H3K4me1_hg19.span](http://artyomovlab.wustl.edu/publications/supp_materials/4Oleg/span/GSM1102793_CD14_H3K4me1_hg19.span)
   SPAN precomputed model
1) [markup.bed](http://artyomovlab.wustl.edu/publications/supp_materials/4Oleg/span/markup.bed) predefined manual markup
   for semi-supervised peak calling procedure
2) [GSM1102793_CD14_H3K4me1_hg19_q0.05_peaks.narrowPeak](http://artyomovlab.wustl.edu/publications/supp_materials/4Oleg/span/GSM1102793_CD14_H3K4me1_hg19_q0.05_peaks.narrowPeak)
   peaks produced by [MACS2](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2008-9-9-r137)
3) [GSM1102793_CD14_H3K4me1_hg19_broad_0.1_peaks.broadPeak](http://artyomovlab.wustl.edu/publications/supp_materials/4Oleg/span/GSM1102793_CD14_H3K4me1_hg19_broad_0.1_peaks.broadPeak)
   peask produces by MACS2 `--broad`
4) [GSM1102793_CD14_H3K4me1_hg19-W200-G600-FDR0.05-island.bed](http://artyomovlab.wustl.edu/publications/supp_materials/4Oleg/span/GSM1102793_CD14_H3K4me1_hg19-W200-G600-FDR0.05-island.bed)
   peaks produced by [SICER](https://academic.oup.com/bioinformatics/article/25/15/1952/212783) <br>
   <small>Peaks were obtained by MACS2 and SICER are given for comparison purposes.</small>

Please ensure that all necessary tools are installed:
[SPAN](https://research.jetbrains.org/groups/biolabs/projects/span-peak-analyzer/) peak caller and
[JBR](https://research.jetbrains.org/groups/biolabs/projects/jbr-genome-browser/) Genome Browser.

Fit unsupervised SPAN statistical data model
--------------------------------------------

<small>
You may skip this step and download precomputed SPAN model: 
<a href="http://artyomovlab.wustl.edu/publications/supp_materials/4Oleg/span/GSM1102793_CD14_H3K4me1_hg19.span">GSM1102793_CD14_H3K4me1_hg19.span</a>
</small>

Run SPAN locally or on your computational cluster. If your run SPAN on a multiprocessor machine configure parallelism
level for better performance using `--threads` option:

```
java -Xmx4G -jar span.jar analyze -t GSM1102793_CD14_H3K4me1_hg19.bam -c GSM1102807_CD14_input_hg19.bam --chrom.sizes hg19.chrom.sizes --threads 4
```

SPAN output example:

```
[Mar 5, 2021 13:21:07] SPAN 0.13.5244 built on August 12, 2020
[Mar 5, 2021 13:21:07] COMMAND: analyze -t GSM1102793_CD14_H3K4me1_hg19.bam -c GSM1102807_CD14_input_hg19.bam --chrom.sizes hg19.chrom.sizes --threads 4
...
[Mar 5, 2021 13:27:19] Model saved: fit/GSM1102793_CD14_H3K4me1_hg19_GSM1102807_CD14_input_hg19_200#cacfe.span
```

We will be using `.fit/GSM1102793_CD14_H3K4me1_hg19_GSM1102807_CD14_input_hg19_200#cacfe.span` model file for
semi-supervised peak calling procedure.

Upload signal visualization files to JBR
----------------------------------------

1) Launch JBR Genome Browser. If your current session isn't hg19, create a new hg19 session
   using `File | New Session...`

2) Upload signal
   file [GSM1102793_CD14_H3K4me1_hg19.bw](http://artyomovlab.wustl.edu/publications/supp_materials/4Oleg/span/GSM1102793_CD14_H3K4me1_hg19.bw).<br>
   Import it as a remote tracks using `File | Load URL(s)...` menu action or as local file
   using `File | Load BED file...` or `File | Load BigWig / Wig / BigBed file...`.<br>
   See JBR Genome Browser [documentation](https://github.com/JetBrains-Research/jbr/wiki) for more details.
3) Alternatively you can open preconfigured session
   file [data.yaml](http://artyomovlab.wustl.edu/publications/supp_materials/4Oleg/span/data.yaml)
   as remote file `File | Load URLS(s)` or from local file `File | Open Session`.<br>
   <small>Session contain ChIP-seq signal, semi-supervised markup data and all the peak files mentioned behind.</small>

Create manual markup
--------------------

1) Select an appropriate zoom level to make separate peaks distinguishable from background. For instance, open the
   following location: `chr15:50202368-50519778`<br>
   Recommended zoom levels:
    * `5-10` kbp for TFs and narrow histone modifications
    * `50-100` kbp for broad histone modifications
2) Four supervised annotation types are supported:
    * **<span style="color:#a545ee">peaks</span>** : there is at least one peak in the labeled area
    * **<span style="color:#c0c0c0">noPeaks</span>** : there are no peaks in the labeled area
    * **<span style="color:#6fbc70">peakStart</span>** : exactly one peak starts in the labeled area
    * **<span style="color:#ff4c4c">peakEnd</span>** : exactly one peak ends in the labeled area <br>

   <small>**<span style="color:#6fbc70">peakStart</span>** and **<span style="color:#ff4c4c">peakEnd</span>** are not
   paired and may refer to different peaks.</small>
3) Enable JBR Genome Browser annotations mode using JBR main menu action `SPAN | Peaks Annotation Mode`.<br>
   Repeat the following procedure:
    * Press and hold *SHIFT+ALT*, use mouse drag-n-drop for selecting genome region, use *ESC* to clear selection
    * Set the annotation type by clicking on four label buttons or pressing *N/P/S/E* key on keyboard
4) You can import and export markup as BED files using `Import` and `Export` buttons on the annotator panel.<br>
   <small>Predefined markup file is available to
   download: <a href="http://artyomovlab.wustl.edu/publications/supp_materials/4Oleg/span/markup.bed">markup.bed</a>
   .</small>

For details on creating annotation please refer to
JBR [documentation](https://github.com/JetBrains-Research/jbr/wiki/Span-Tuning).

Upload SPAN model into JBR session
--------------------------

Once you have SPAN model fitted, load it into JBR using JBR main menu `File | Load SPAN model...` action. <br>
While importing SPAN models, JBR does preliminary peak calling with default SPAN parameters (`FDR=1.0E-6`, `GAP=5`).<br>
<small>Precomputed model is available
here: <a href="http://artyomovlab.wustl.edu/publications/supp_materials/4Oleg/span/GSM1102793_CD14_H3K4me1_hg19.span">
GSM1102793_CD14_H3K4me1_hg19.span</a></small>

Perform supervised learning procedure
-------------------------------------

1) You can perform learning procedure for all SPAN models loaded in JBR at once by using `SPAN | Tune SPAN models...`
   action from the main menu. <br>
   Alternatively, you can work only with a selected SPAN model track(s), choose `Tune SPAN model` from context menu.

2) Export peaks to BED file To export peaks for all loaded SPAN model tracks, select `SPAN | Export SPAN Peaks...`
   action from the main menu and choose the target directory.<br>
   Alternatively, you can export peaks for selected track(s) only: choose `Export SPAN model peaks...` from the context
   menu.

Final step
-----------

After you have performed the semi-supervised tuning procedure you can see resulting peaks file statistics including
number of peaks, average length, etc. by selecting track(s) and using `About Tracks` action from the context menu.<br>
If precomputed markup [markup.bed](http://artyomovlab.wustl.edu/publications/supp_materials/4Oleg/span/markup.bed) was
used, expect to see `FDR1E-09` and `GAP=10` parameters after tuning procedure, with the `2040` total number of peaks.
