## 引言

> **生信技能树** 推文 [GSEA 确实搭配热图后更直观易懂](https://mp.weixin.qq.com/s?src=11&timestamp=1667203425&ver=4137&signature=iUWfSGMZUIfOetsz-cMe8OEap0fRCVlA9vKUx96D2GtjN-oMbfQ32ubj4T7UiXrfw3ljw-yIOz6SlXfqzSRVXgBtGCSdJZtPVquehGTDv9BYPxDsfu7t9Kjxa*hW07fJ&new=1),展示 GSEA 富集图形下面添加了基因的热图,推文也提供了代码。有粉丝直接把推文发我了,啥也没说,意思我懂,不就是让我操作一波吗?幸好我有 **GseaVis** 的架子了,往上面再添几个小部件吧。

**文献图形展示:**

![](https://files.mdnice.com/user/15573/62a38cd6-5f93-41f8-8fe2-05cf290252de.jpg)

**解释:**

> 下面的热图应该是富集到该通路里的 core enrichment 基因的表达量热图。

## 安装

重新安装获取新功能:

```R
# install.packages("devtools")
devtools::install_github("junjunlab/GseaVis")
```

**欢迎大家在 github 上留下你的小心心。话说真的没人去点吗?**

## 数据准备

肯定是需要`表达量文件`和`差异基因`的,这里我用自己的数据,你们用你们自己的,我就不提供了。表达量文件可以是 **tpm/fpkm/rpkm**:

```R
library(clusterProfiler)
library(org.Mm.eg.db)
library(GseaVis)

# load diff
diff <- read.csv('diffdata.csv') %>%
  arrange(desc(log2FoldChange))

genelist <- diff$log2FoldChange
names(genelist) <- diff$gene_name

# check
head(genelist,3)
#    Aplnr    Foxf1     Bmp5
# 13.45176 13.35322 12.02845

# load tpm
expr <- read.csv('tpm.csv')

# check
head(expr,3)
#   gene_name  day0_rep1  day0_rep2 day4_rep1 day4_rep2
# 1     Gnai3 155.689704 147.752705 361.38421 339.49937
# 2     Cdc45  68.347917  65.870974  61.79624  55.27016
# 3       H19   5.850431   7.558738 794.35331 637.19978
```

> **注意:** 表达量文件第一列必须是基因名哦!

开始富集分析:

```R
# GO enrich
ego <- gseGO(geneList     = genelist,
             OrgDb        = org.Mm.eg.db,
             ont          = "BP",
             keyType      = 'SYMBOL',
             minGSSize    = 100,
             maxGSSize    = 500,
             pvalueCutoff = 0.05,
             verbose      = FALSE)
```

## 单通路绘图

开始画图,默认画一个,`geneExpHt`参数添加热图,`exp`参数添加表达量文件:

```R
# default plot
gseaNb(object = ego,
       geneSetID = 'GO:0003205',
       add.geneExpHt = T,
       exp = expr)
```

![](https://files.mdnice.com/user/15573/841ede0c-ee67-480d-a87a-103760e9ec9d.png)

保留上面部分:

```R
# subplot
gseaNb(object = ego,
       geneSetID = 'GO:0003205',
       add.geneExpHt = T,
       exp = expr,
       subPlot = 2)
```

![](https://files.mdnice.com/user/15573/d5757538-0865-438f-aa4d-ffa7cc419e2c.png)

修改热图颜色:

```R
# change heatmap colors
gseaNb(object = ego,
       geneSetID = 'GO:0003205',
       add.geneExpHt = T,
       exp = expr,
       subPlot = 2,
       exp.col = c('green','black','red'))
```

![](https://files.mdnice.com/user/15573/4febb3b1-d8e2-4c4a-b01e-22c2d3e29825.png)

修改样本顺序:

```R
# change heatmap sample orders
gseaNb(object = ego,
       geneSetID = 'GO:0003205',
       add.geneExpHt = T,
       exp = expr,
       subPlot = 2,
       exp.col = c('green','black','red'),
       sample.order = c(paste('day4_rep',1:2,sep = ''),
                        paste('day0_rep',1:2,sep = '')))
```

![](https://files.mdnice.com/user/15573/a3a6412e-d8b7-4d13-8218-55a729dc647b.png)

调整基因标签大小:

```R
# change gene text size
gseaNb(object = ego,
       geneSetID = 'GO:0007368',
       add.geneExpHt = T,
       exp = expr,
       subPlot = 2,
       ght.geneText.size = 12)
```

![](https://files.mdnice.com/user/15573/56d660cb-7b7e-41aa-b2d2-ad0e94518de9.png)

默认会对表达量文件进行 **scale** 操作,你也可以设置为`false`:

```R
# no scale expression
gseaNb(object = ego,
       geneSetID = 'GO:0007368',
       add.geneExpHt = T,
       exp = expr,
       subPlot = 2,
       ght.geneText.size = 12,
       scale.exp = F)
```

![](https://files.mdnice.com/user/15573/6a0b1f9e-246d-4062-b9bc-462689a06dd9.png)

修改热图相对高度:

```R
# relative height
gseaNb(object = ego,
       geneSetID = 'GO:0007368',
       add.geneExpHt = T,
       exp = expr,
       subPlot = 2,
       ght.geneText.size = 12,
       ght.relHight = 0.2)
```

![](https://files.mdnice.com/user/15573/7271dbc8-412e-45da-9b1b-85f9384affb2.png)

新样式 GSEA 可视化:

```R
# new style gsea
gseaNb(object = ego,
       geneSetID = 'GO:0007368',
       add.geneExpHt = T,
       exp = expr,
       subPlot = 2,
       ght.geneText.size = 12,
       newGsea = T)
```

![](https://files.mdnice.com/user/15573/82eb06d1-8bf7-48b5-9052-6c3df3872acb.png)

## 多通路绘图

当然也可以支持多个通路可视化:

```R
# multiple terms
gseaNb(object = ego,
       geneSetID = c('GO:0007368','GO:0006304'),
       add.geneExpHt = T,
       exp = expr,
       subPlot = 2,
       ght.geneText.size = 12,
       addPval = T,
       pvalX = 1,pvalY = 1)
```

![](https://files.mdnice.com/user/15573/b178d746-71a4-4871-b51c-b3d82fd7e568.png)

此时热图是 **融合了多个通路的基因**, 你还可以对热图 **按通路进行分面展示**:

```
# facet heatmap
gseaNb(object = ego,
       geneSetID = c('GO:0007368','GO:0006304'),
       add.geneExpHt = T,
       exp = expr,
       subPlot = 2,
       ght.geneText.size = 12,
       addPval = T,
       pvalX = 1,pvalY = 1,
       ght.facet = T)
```

![](https://files.mdnice.com/user/15573/81d65b33-8851-4654-aa8b-b76e97ce8624.png)

调整分面,这里选了两个上下调的通路:

```R
# adjust facet scales
gseaNb(object = ego,
       geneSetID = c('GO:0007368','GO:0006304'),
       add.geneExpHt = T,
       exp = expr,
       subPlot = 2,
       ght.geneText.size = 12,
       addPval = T,
       pvalX = 1,pvalY = 1,
       ght.facet = T,
       ght.facet.scale = "fixed")
```

![](https://files.mdnice.com/user/15573/39a5b75c-4567-4bba-ba39-c28cc33a0d0b.png)

有时候通路间会共享一些基因:

```R
# some terms share same genes
gseaNb(object = ego,
       geneSetID = c('GO:0007368','GO:0003205'),
       add.geneExpHt = T,
       exp = expr,
       subPlot = 2,
       ght.geneText.size = 6,
       addPval = T,
       pvalX = 1,pvalY = 1,
       ght.facet = T,
       ght.facet.scale = "fixed")
```

![](https://files.mdnice.com/user/15573/e0fa05cf-f893-4dca-abfe-0dcf62b53ea8.png)

当然你也可以 **调整分面的顺序**:

```R
# change facet order
gseaNb(object = ego,
       geneSetID = c('GO:0007368','GO:0003205'),
       add.geneExpHt = T,
       exp = expr,
       subPlot = 2,
       ght.geneText.size = 10,
       addPval = T,
       pvalX = 1,pvalY = 1,
       ght.facet = T,
       termID.order = c('GO:0007368','GO:0003205'))
```

![](https://files.mdnice.com/user/15573/a0f9d14d-7772-41cc-8986-0e45cf4bb5a7.png)

> **注意:** 这里热图基因的顺序是按 rank 来排序的。也就是 **foldChange**。

## 结尾

> **怎么说,拿来吧你!**
