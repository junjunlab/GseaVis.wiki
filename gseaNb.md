## Input

You can put the **clusterProfiler** `GSEA`/`gseGO`/`gseKEGG` enrichment results as input, here just use `GSEA` function returned result as input to be test data.

## Load test data

let's load our test data:

```R
# load data
test_data <- system.file("extdata", "gseaRes.RDS", package = "GseaVis")
gseaRes <- readRDS(test_data)
gseaRes
# Gene Set Enrichment Analysis
#
#...@organism 	 UNKNOWN
#...@setType 	 UNKNOWN
#...@geneList 	 Named num [1:27970] 6.02 5.96 5.84 5.8 5.72 ...
 - attr(*, "names")= chr [1:27970] "Ecscr" "Gm32341" "B130034C11Rik" "Hkdc1" ...
#...nPerm
#...pvalues adjusted by 'BH' with cutoff <1
#...4917 enriched terms found
'data.frame':	4917 obs. of  11 variables:
 $ ID             : chr  "GOBP_REGULATION_OF_VASCULOGENESIS" "GOBP_AMEBOIDAL_TYPE_CELL_MIGRATION" "GOBP_REGULATION_OF_OSSIFICATION" "GOBP_NEGATIVE_REGULATION_OF_EPITHELIAL_CELL_PROLIFERATION" ...
 $ Description    : chr  "GOBP_REGULATION_OF_VASCULOGENESIS" "GOBP_AMEBOIDAL_TYPE_CELL_MIGRATION" "GOBP_REGULATION_OF_OSSIFICATION" "GOBP_NEGATIVE_REGULATION_OF_EPITHELIAL_CELL_PROLIFERATION" ...
 $ setSize        : int  14 382 106 110 322 209 228 278 11 34 ...
 $ enrichmentScore: num  0.803 -0.345 -0.461 -0.456 -0.346 ...
 $ NES            : num  1.85 -1.39 -1.61 -1.58 -1.36 ...
 $ pvalue         : num  0.000273 0.00051 0.000528 0.000543 0.000853 ...
 $ p.adjust       : num  0.667 0.667 0.667 0.667 0.686 ...
 $ qvalues        : num  0.667 0.667 0.667 0.667 0.686 ...
 $ rank           : num  1515 7626 6611 7802 7751 ...
 $ leading_edge   : chr  "tags=29%, list=5%, signal=27%" "tags=36%, list=27%, signal=27%" "tags=39%, list=24%, signal=30%" "tags=42%, list=28%, signal=30%" ...
 $ core_enrichment: chr  "Adm/Ramp2/Hey2/Asb4" "Akap12/Ceacam1/Zeb2/Foxp1/Efnb2/Tpbg/Hyal1/Mmp9/Slc8a1/Pfn2/Ltb4r2/Ilk/Bcar1/Gipc1/Plpp3/Arhgef7/Prkx/Epha2/Hda"| __truncated__ "Ddr2/Ifitm5/S1pr1/Tgfb1/Intu/Sox11/Bmp7/Bmpr2/Mdk/Smad3/Fbn2/Tent5a/Adgrv1/Calca/Matn1/Enpp1/Twist1/Alox5/Ccn1/"| __truncated__ "Sparc/Tgfbr3/Ift172/Flt1/Sfrp2/Ceacam1/Pex2/Cdkn1b/Maged1/Efnb2/Klf9/Sfn/Nupr1/Aqp11/Tgfb2/Robo1/Tgfb1/Nr2f2/Rb"| __truncated__ ...
#...Citation
T Wu, E Hu, S Xu, M Chen, P Guo, Z Dai, T Feng, L Zhou, W Tang, L Zhan, X Fu, S Liu, X Bo, and G Yu.
 clusterProfiler 4.0: A universal enrichment tool for interpreting omics data.
 The Innovation. 2021, 2(3):100141
```

## classic plot

Give a specific **term name** to plot:

```R
# all plot
gseaNb(object = gseaRes,
       geneSetID = 'GOBP_NUCLEOSIDE_DIPHOSPHATE_METABOLIC_PROCESS')
```

![](https://files.mdnice.com/user/15573/c5b1faea-b8d3-44cb-8e10-93c4bd80e619.png)

Only retain curve:

```R
# retain curve
gseaNb(object = gseaRes,
       geneSetID = 'GOBP_NUCLEOSIDE_DIPHOSPHATE_METABOLIC_PROCESS',
       subPlot = 1)
```

![](https://files.mdnice.com/user/15573/a801a86f-56f8-4d01-8ca7-1b9787d97b57.png)

Retain curve and heatmap:

```R
# retain curve and heatmap
gseaNb(object = gseaRes,
       geneSetID = 'GOBP_NUCLEOSIDE_DIPHOSPHATE_METABOLIC_PROCESS',
       subPlot = 2)
```

![](https://files.mdnice.com/user/15573/0d98358d-bac0-4ae7-9a71-35a026d34cf6.png)

Wrap the term name if it is so long:

```R
# wrap the term title
gseaNb(object = gseaRes,
       geneSetID = 'GOBP_NUCLEOSIDE_DIPHOSPHATE_METABOLIC_PROCESS',
       subPlot = 2,
       termWidth = 30)
```

![](https://files.mdnice.com/user/15573/0424cf22-3703-4ff1-80c1-3ba1ccb0592e.png)

Mark your gene in this pathway:

```R
# add gene in specific pathway
mygene <- c("Entpd8","Htr2a","Nt5e","Actn3","Entpd1",
            "Pfkp", "Tpi1","Igf1","Ddit4","Ak9")

# plot
gseaNb(object = gseaRes,
       geneSetID = 'GOBP_NUCLEOSIDE_DIPHOSPHATE_METABOLIC_PROCESS',
       subPlot = 2,
       addGene = mygene)
```

![](https://files.mdnice.com/user/15573/4d9761db-8513-419e-ae32-799581e6fa5a.png)

Change gene name color and arrow type:

```R
# change gene color and arrow type
gseaNb(object = gseaRes,
       geneSetID = 'GOBP_NUCLEOSIDE_DIPHOSPHATE_METABOLIC_PROCESS',
       subPlot = 2,
       addGene = mygene,
       arrowType = 'open',
       geneCol = 'black')
```

![](https://files.mdnice.com/user/15573/4091bae5-4435-45e6-aab4-62fe798aef5f.png)

Retain all plot:

```R
# all plot
gseaNb(object = gseaRes,
       geneSetID = 'GOBP_NUCLEOSIDE_DIPHOSPHATE_METABOLIC_PROCESS',
       subPlot = 3,
       addGene = mygene,
       rmSegment = TRUE)
```

![](https://files.mdnice.com/user/15573/b12b9dde-c998-41b5-9af8-fbc27e4bab50.png)

## New style GSEA

Let's see new style plot:

```R
# new style GSEA
gseaNb(object = gseaRes,
       geneSetID = 'GOBP_NUCLEOSIDE_DIPHOSPHATE_METABOLIC_PROCESS',
       newGsea = T)
```

![](https://files.mdnice.com/user/15573/5c7f49c4-481d-4a44-9249-45ed7f7b0092.png)

Remove point:

```R
# new style GSEA remove point
gseaNb(object = gseaRes,
       geneSetID = 'GOBP_NUCLEOSIDE_DIPHOSPHATE_METABOLIC_PROCESS',
       newGsea = T,
       addPoint = F)
```

![](https://files.mdnice.com/user/15573/b20b41b9-508b-48d4-bcf4-3d059efc5f28.png)

You can change heatmap color:

```R
# change heatmap color
gseaNb(object = gseaRes,
       geneSetID = 'GOBP_NUCLEOSIDE_DIPHOSPHATE_METABOLIC_PROCESS',
       newGsea = T,
       addPoint = F,
       newHtCol = c("blue","white", "red"))
```

![](https://files.mdnice.com/user/15573/7595d197-f95d-4d10-95f7-1be58eba5426.png)

Add gene name:

```R
# new style GSEA with gene name
gseaNb(object = gseaRes,
       geneSetID = 'GOBP_NUCLEOSIDE_DIPHOSPHATE_METABOLIC_PROCESS',
       newGsea = T,
       addGene = mygene)
```

![](https://files.mdnice.com/user/15573/2c7ffbde-2bcb-4ec9-9737-1fac5e92a9a5.png)

Remove segment line:

```R
# remove red segment
gseaNb(object = gseaRes,
       geneSetID = 'GOBP_NUCLEOSIDE_DIPHOSPHATE_METABOLIC_PROCESS',
       newGsea = T,
       rmSegment = T,
       addGene = mygene)
```

![](https://files.mdnice.com/user/15573/727e86c1-2a6a-40bb-a523-02efab067c4e.png)

Remove heatmap:

```R
# remove heatmap
gseaNb(object = gseaRes,
       geneSetID = 'GOBP_NUCLEOSIDE_DIPHOSPHATE_METABOLIC_PROCESS',
       newGsea = T,
       rmSegment = T,
       rmHt = T,
       addGene = mygene)
```

![](https://files.mdnice.com/user/15573/fde5859c-ca63-4585-8ede-c9662c32ebe7.png)

## Add NES and Pvalue

You can also add **NES scores** and **Pvalue**:

```R
# add pvalue and NES
gseaNb(object = gseaRes,
       geneSetID = 'GOBP_NUCLEOSIDE_DIPHOSPHATE_METABOLIC_PROCESS',
       newGsea = T,
       addGene = mygene,
       addPval = T)
```

![](https://files.mdnice.com/user/15573/3be36f34-6aa8-44cd-a8d5-542fd40ddaf9.png)

Control pvalue label **position** and **color**:

```R
# control label ajustment
gseaNb(object = gseaRes,
       geneSetID = 'GOBP_NUCLEOSIDE_DIPHOSPHATE_METABOLIC_PROCESS',
       newGsea = T,
       addGene = mygene,
       addPval = T,
       pvalX = 0.75,pvalY = 0.8,
       pCol = 'black',
       pHjust = 0)
```

![](https://files.mdnice.com/user/15573/34e93e30-588e-4316-92f7-42cf24f1e019.png)

Classic plot with pvalue label:

```R
# clsaasic with pvalue
gseaNb(object = gseaRes,
       geneSetID = 'GOBP_NUCLEOSIDE_DIPHOSPHATE_METABOLIC_PROCESS',
       addGene = mygene,
       addPval = T,
       pvalX = 0.75,pvalY = 0.8,
       pCol = 'black',
       pHjust = 0)
```

![](https://files.mdnice.com/user/15573/f61479e4-9df9-489e-b3a4-99a41f332b2f.png)

## Multiple GSEA plot

You can use **loop** function to plot **multiple GSEA plots**:

```R
# bacth plot
terms <- c('GOBP_NUCLEOSIDE_DIPHOSPHATE_METABOLIC_PROCESS',
           'GOBP_REGULATION_OF_OSSIFICATION',
           'GOBP_TISSUE_MIGRATION',
           'GOBP_CELL_MATRIX_ADHESION')

# plot
lapply(terms, function(x){
  gseaNb(object = gseaRes,
         geneSetID = x,
         addPval = T,
         pvalX = 0.75,pvalY = 0.75,
         pCol = 'black',
         pHjust = 0)
}) -> gseaList

# combine
cowplot::plot_grid(plotlist = gseaList,ncol = 2,align = 'hv')
```

![image](https://user-images.githubusercontent.com/64965509/189856028-e3dd0a97-a920-46ae-9a93-5ff033052579.png)

Retain curve and heatmap:

```R
# retain curve and heatmap
# plot
lapply(terms, function(x){
  gseaNb(object = gseaRes,
         geneSetID = x,
         addPval = T,
         pvalX = 0.75,pvalY = 0.75,
         pCol = 'black',
         pHjust = 0,
         subPlot = 2)
}) -> gseaList1

# combine
cowplot::plot_grid(plotlist = gseaList1,ncol = 2,align = 'hv')
```

![](https://files.mdnice.com/user/15573/bc91a2b4-16e7-46d3-9240-9f426e25d03b.png)

New style plot:

```R
# new style plot
# plot
lapply(terms, function(x){
  gseaNb(object = gseaRes,
         geneSetID = x,
         newGsea = T,
         addPval = T,
         pvalX = 0.75,pvalY = 0.75,
         pCol = 'black',
         pHjust = 0,
         subPlot = 2)
}) -> gseaList1

# combine
cowplot::plot_grid(plotlist = gseaList1,ncol = 2,align = 'hv')
```

![](https://files.mdnice.com/user/15573/4bbd7f42-036d-47ed-928c-0861832c7289.png)

## More parameters

More parameters pleas refer to:

```R
?gseaNb
```
