FROM bioconductor/bioconductor_docker:RELEASE_3_21

RUN R -e "BiocManager::install('GENESIS')"
RUN R -e "BiocManager::install('SPAtest')"

CMD ["/bin/bash"]
