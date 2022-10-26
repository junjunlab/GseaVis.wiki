## 引言

> Y 叔的 **gseaplot2** 可以可视化多条通路,但是 **GseaVis** 只能可视化单条通路的,有小伙伴也想让 **GseaVis** 来可视化多条通路,于是花了一些时间改了改代码,仿照着 **gseaplot2** 的样子画画。

## 安装

**github 地址:**

> **_https://github.com/junjunlab/GseaVis_**

![](https://files.mdnice.com/user/15573/edf18ff9-1a80-4156-844f-b3f64ab1202e.png)

重新安装获取新功能:

```R
# install.packages("devtools")
devtools::install_github("junjunlab/GseaVis")
```

**欢迎大家在 github 上留下你的小心心。**

## 测试

加载测试数据:

```R
library(GseaVis)

# load data
test_data <- system.file("extdata", "gseaRes.RDS", package = "GseaVis")
gseaRes <- readRDS(test_data)
```

选择多条通路绘图:

```R
geneSetID = c('GOBP_NUCLEOSIDE_DIPHOSPHATE_METABOLIC_PROCESS',
              'GOBP_REGULATION_OF_OSSIFICATION',
              'GOBP_TISSUE_MIGRATION')

# all plot
gseaNb(object = gseaRes,
       geneSetID = geneSetID)
```

![](https://files.mdnice.com/user/15573/0a72d9a7-47c3-4605-b478-a2f28ea9ff32.png)

保留上面两个图层:

```R
# sub plot
gseaNb(object = gseaRes,
       geneSetID = geneSetID,
       subPlot = 2)
```

![](https://files.mdnice.com/user/15573/4d628bd2-a8a2-4a2d-bc7d-69317a6dec1d.png)

当然你也可以去除热图:

```R
# remove heatbar
gseaNb(object = gseaRes,
       geneSetID = geneSetID,
       subPlot = 2,
       rmHt = T)
```

![](https://files.mdnice.com/user/15573/4a5f1ba4-9ca2-4d57-bf73-5fa673ceed75.png)

调整图例`位置`和`长度`:

```R
# wrap term name and adjust position
gseaNb(object = gseaRes,
       geneSetID = geneSetID,
       subPlot = 2,
       termWidth = 35,
       legend.position = c(0.8,0.8))
```

![](https://files.mdnice.com/user/15573/9ea4f176-f9e3-4d51-a918-90e9e89a2922.png)

当然你还可以标注通路里的基因名称:

```R
# add gene name
gene <- c("Entpd8","Htr2a","Nt5e","Actn3","Entpd1",
          "Pfkp", "Tpi1","Igf1","Ddit4","Ak9")

gseaNb(object = gseaRes,
       geneSetID = geneSetID,
       subPlot = 2,
       termWidth = 35,
       legend.position = c(0.8,0.8),
       addGene = gene)
```

![](https://files.mdnice.com/user/15573/44bcb9bd-505e-4ccf-bbc6-4a0c0cb447b0.png)

你还可以添加`NES`和`P`值,不过我这里 **采用了表格的形式**:

```R
# add NES and Pvalue
gseaNb(object = gseaRes,
       geneSetID = geneSetID,
       subPlot = 2,
       termWidth = 35,
       legend.position = c(0.8,0.8),
       addGene = gene,
       addPval = T,
       pvalX = 0.05,pvalY = 0.05)
```

![](https://files.mdnice.com/user/15573/47c32e8d-bcc4-492c-a9dc-f2d2bc632d5f.png)

修改线条颜色, **如果超过四个通路,你可能得自己提供颜色,因为默认只有三个颜色**:

```R
# change line color
gseaNb(object = gseaRes,
       geneSetID = geneSetID,
       subPlot = 2,
       termWidth = 35,
       legend.position = c(0.8,0.8),
       addGene = gene,
       addPval = T,
       pvalX = 0.05,pvalY = 0.05,
       curveCol = jjAnno::useMyCol('paired',3))
```

![](https://files.mdnice.com/user/15573/489582d9-14c7-46a5-90ce-317f71f3d917.png)

## 结尾

> 感兴趣的小伙伴可以试试。有任何问题或者疑问欢迎在 github 留言讨论。
