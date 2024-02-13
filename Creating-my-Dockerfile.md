# Introduction

# Objective

Objective is to build my own Dockerfile

# Content

I started to set up my Dockerfile after going through lecture videos and tutorials. At first I had difficulties with Docker because it was my first time occupying Docker. After couple lectures and slide I was able to create my own Dockerfile based on the guidelines. 

```{r}
FROM risserlin/bcb420-base-image:winter2024-arm64
RUN R -e 'install.packages(c("pheatmap"))'
RUN R -e 'BiocManager::install(c("DESeq2"))'

```