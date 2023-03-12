Semi-supervised peak calling example
=====================================
This document contains a description of the semi-supervised peak calling method together with the test dataset.

Please install all necessary tools:
[SPAN](https://github.com/JetBrains-Research/span) Peak Caller and
[JBR](https://github.com/JetBrains-Research/jbr) Genome Browser.

The semi-supervised algorithm consists of the following steps:
1) Fit unsupervised SPAN statistical data model 
2) Upload treatment alignment visualization files to JBR 
3) Create manual markup 
4) Upload the SPAN model directly into the JBR session 
5) Perform supervised learning procedure

Required files:

1) [Monocyte_H3K4me1_hg38_ENCFF396RZF.bam](https://artyomovlab.wustl.edu/publications/supp_materials/4Oleg/span_example/Monocyte_H3K4me1_hg38_ENCFF396RZF.bam)
   Histone [H3K4me1](https://www.encodeproject.org/experiments/ENCSR400VWA/) ChIP-Seq of Human Monocytes
2) [Monocyte_Control_hg38_ENCFF328STD.bam](https://artyomovlab.wustl.edu/publications/supp_materials/4Oleg/span_example/Monocyte_Control_hg38_ENCFF328STD.bam)
   ChIP-Seq [Control](https://www.encodeproject.org/experiments/ENCSR444GJM/) of Human Monocytes
3) [hg38.chrom.sizes](http://hgdownload.cse.ucsc.edu/goldenpath/hg38/bigZips/hg38.chrom.sizes) UCSC genome file for
   hg38.
4) [Monocyte_H3K4me1_hg38_ENCFF396RZF.bw)](https://artyomovlab.wustl.edu/publications/supp_materials/4Oleg/span_example/Monocyte_H3K4me1_hg38_ENCFF396RZF.bw)
   treatment alignment visualization file

All BAM files were aligned to the hg38 human genome reference.

Additional files:

1) [Monocyte_H3K4me1_hg38_ENCFF396RZF.span](https://artyomovlab.wustl.edu/publications/supp_materials/4Oleg/span_example/Monocyte_H3K4me1_hg38_ENCFF396RZF.span)
   SPAN precomputed model
2) [Monocyte_H3K4me1_hg38_ENCFF396RZF_q0.05_peaks.narrowPeak](https://artyomovlab.wustl.edu/publications/supp_materials/4Oleg/span_example/Monocyte_H3K4me1_hg38_ENCFF396RZF_q0.05_peaks.narrowPeak)
   peaks produced by [MACS2](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2008-9-9-r137)
3) [Monocyte_H3K4me1_hg38_ENCFF396RZF_broad0.1_peaks.broadPeak](https://artyomovlab.wustl.edu/publications/supp_materials/4Oleg/span_example/Monocyte_H3K4me1_hg38_ENCFF396RZF_broad0.1_peaks.broadPeak)
   peaks produces by MACS2 `--broad`
4) [Monocyte_H3K4me1_hg38_ENCFF396RZF-W200-G600-islands-summary-FDR0.01.bed](https://artyomovlab.wustl.edu/publications/supp_materials/4Oleg/span_example/Monocyte_H3K4me1_hg38_ENCFF396RZF-W200-G600-islands-summary-FDR0.01.bed)
   peaks produced by [SICER](https://academic.oup.com/bioinformatics/article/25/15/1952/212783) <br>
   <small>Peaks obtained by MACS2 and SICER are given for comparison purposes.</small>

Fit unsupervised SPAN statistical data model
--------------------------------------------

Launch SPAN with the following command line.

```
java -Xmx8G -jar span.jar analyze -t Monocyte_H3K4me1_hg38_ENCFF396RZF.bam -c Monocyte_Control_hg38_ENCFF328STD.bam --chrom.sizes hg38.chrom.sizes --threads 4
```

SPAN model will be saved under `/fit` folder. The model file will be later used for semi-supervised peak calling
procedure.

<small>
You may skip this step if you have already downloaded the precomputed SPAN model.</small>


Upload signal visualization files to JBR
----------------------------------------

1) Launch JBR Genome Browser. If your current session isn't hg38, create a new hg38 session
   using `File | New Session...`

2) Upload treatment and control
   files: [Monocyte_H3K4me1_hg38_ENCFF396RZF.bw)](https://artyomovlab.wustl.edu/publications/supp_materials/4Oleg/span_example/Monocyte_H3K4me1_hg38_ENCFF396RZF.bw)
   and [Monocyte_Control_hg38_ENCFF328STD.bw](https://artyomovlab.wustl.edu/publications/supp_materials/4Oleg/span_example/Monocyte_Control_hg38_ENCFF328STD.bw).<br>
   Open files as remote URLs `File | Load URL(s)...` menu action or as local file
   using `File | Load BED file...` or `File | Load BigWig / Wig / BigBed file...`.<br>
   See JBR Genome Browser [documentation](https://github.com/JetBrains-Research/jbr/wiki) for more details.

3) Alternatively, you can open preconfigured session
   file [example.yaml](https://artyomovlab.wustl.edu/publications/supp_materials/4Oleg/span_example/example.yaml)
   as remote file `File | Load URLS(s)` or from local file `File | Open Session`.<br>
   <small>Session contain ChIP-seq signal visualization, semi-supervised markup data and all the peak files mentioned
   behind.</small>

Create manual markup
--------------------

1) Select an appropriate zoom level to make separate peaks distinguishable from background. \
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
3) Enable JBR Genome Browser annotations mode using JBR menu action `SPAN | Peaks Annotation Mode`.<br>
   Repeat the following procedure:
    * Press and hold *SHIFT+ALT*, use mouse drag-n-drop to select genome region, use *ESC* to clear selection
    * Set the annotation type by clicking four label buttons or pressing the *N/P/S/E* key on the keyboard
4) You can import and export markup as BED files using `Import` and `Export` buttons on the annotator panel.<br>

For details on creating annotation, please refer to
JBR [documentation](https://github.com/JetBrains-Research/jbr/wiki/Span-Tuning).

Upload SPAN model into JBR session
--------------------------

Once you have SPAN model fitted, load it into JBR using menu action  `File | Load SPAN model...` <br>

Perform supervised learning procedure
-------------------------------------

1) You can perform learning procedure for all SPAN models loaded in JBR at once by using `SPAN | Tune SPAN models...`
   action from the main menu. <br>
   Alternatively, you can work only with a selected SPAN model track(s), choose `Tune SPAN model` from context menu.

2) Export peaks to BED file To export peaks for all loaded SPAN model tracks, select `SPAN | Export SPAN Peaks...`
   action from the main menu and choose the target directory.<br>
   Alternatively, export peaks for selected track(s) only: choose `Export SPAN model peaks...` from the context menu.

Final step
-----------

After you have performed the semi-supervised tuning procedure you can see resulting peaks file statistics including
number of peaks, average length, etc. by selecting track(s) and using `About Tracks` action from the context menu.

Should you have any further questions, please do not hesitate to contact us anytime. 