# pb_wdl_base:build4, the base image HumanWGS v4.1.0 uses; it already provides
# samtools, Python with pysam, and jq
FROM quay.io/pacbio/pb_wdl_base@sha256:03cb3c01937eccc907f8ad71c87b258581504572205fe3f31a657e318f3564ae AS base

LABEL MAINTAINER="DNAstack Bioinformatics <bioinformatics@dnastack.com>"

ARG IMAGE_NAME
ENV IMAGE_NAME="${IMAGE_NAME}"
ARG IMAGE_TAG
ENV IMAGE_TAG="${IMAGE_TAG}"
ARG JASMINE_VERSION
ENV JASMINE_VERSION="${JASMINE_VERSION}"

# Jasmine calls 5mCpG from HiFi kinetics
RUN wget --quiet https://github.com/PacificBiosciences/jasmine/releases/download/v${JASMINE_VERSION}/jasmine.tar.xz \
  && tar xf jasmine.tar.xz -C /usr/local \
  && rm jasmine.tar.xz \
  && chown root:root /usr/local/bin/jasmine /usr/local/lib/libonnxruntime.so.* \
  && chmod +x /usr/local/bin/jasmine \
  && jasmine --version

# The base image's Python environment ships without pip
RUN python3 -m ensurepip --upgrade

# install detect_duplicate_rgs
COPY detect_duplicate_rgs/ /opt/detect_duplicate_rgs
RUN python3 -m pip install /opt/detect_duplicate_rgs

# ---

FROM base AS test

RUN python3 -m pip install pytest
RUN python3 -m pytest /opt/detect_duplicate_rgs/tests -v \
  && touch /tests-passed

# ---

FROM base

# Copy marker file from test stage to force tests to run
COPY --from=test /tests-passed /dev/null

WORKDIR /opt
