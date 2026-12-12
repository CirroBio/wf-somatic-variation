# HKU-BAL ClairS v0.5.1 with the environment the wf_somatic_snv processes expect.
# Build and push (one amd64 manifest, no attestation index):
#   docker build --platform linux/amd64 --provenance=false -t public.ecr.aws/cirrobio/clairs:v0.5.1-cirro.1 docker/clairs
#   docker push public.ecr.aws/cirrobio/clairs:v0.5.1-cirro.1
FROM hkubal/clairs:v0.5.1@sha256:c288cc734039e7284c197cf645b76bdae6b42c3a2d69e502ee8203b1ec777423

ENV CLAIRS_PATH=/opt/bin \
    CLAIR_MODELS_PATH=/opt/conda/envs/clairs/bin/clairs_models

# The ClairS env has no bcftools, and adding it there does not co-solve with clair3 2.0.3.
RUN mamba create -y -n bcftools -c conda-forge -c bioconda bcftools && \
    mamba clean --all -y && \
    ln -s /opt/conda/envs/bcftools/bin/bcftools /usr/local/bin/bcftools

# The workflow reads Clair3 models from $CLAIR_MODELS_PATH/clair3_models/<name>. The copy in the
# ClairS model archive is TensorFlow (Clair3 v1), which Clair3 2.x cannot load. Point that folder
# at the PyTorch models bundled with clair3, and add PyTorch conversions of the models named in
# data/clair3_models.tsv that clair3 does not bundle.
ARG CLAIR3_PT=https://www.bio8.cs.hku.hk/clair3/clair3_models_pytorch
ARG CLAIR3_RERIO_PT=https://www.bio8.cs.hku.hk/clair3/clair3_models_rerio_pytorch
RUN set -eu; \
    dest="${CLAIR_MODELS_PATH}/clair3_models"; \
    rm -rf "${dest}"; mkdir "${dest}"; \
    for m in /opt/conda/envs/clairs/bin/models/*/; do ln -s "${m%/}" "${dest}/$(basename "${m}")"; done; \
    fetch() { \
        [ -e "${dest}/$2" ] && return 0; \
        mkdir "${dest}/$2"; \
        for f in pileup.pt full_alignment.pt; do wget -q "$1/${f}" -O "${dest}/$2/${f}"; done; \
    }; \
    fetch "${CLAIR3_RERIO_PT}/r1041_e82_400bps_hac_v420" r1041_e82_400bps_hac_v420; \
    fetch "${CLAIR3_RERIO_PT}/r1041_e82_400bps_sup_v420" r1041_e82_400bps_sup_v420; \
    fetch "${CLAIR3_RERIO_PT}/r104_e81_sup_g5015" ont_r104_e81_sup_g5015; \
    fetch "${CLAIR3_PT}/r941_prom_sup_g5014" r941_prom_sup_g5014; \
    for m in r1041_e82_400bps_hac_v410 r1041_e82_400bps_hac_v420 r1041_e82_400bps_hac_v600 \
             r1041_e82_400bps_sup_v410 r1041_e82_400bps_sup_v420 ont_r104_e81_sup_g5015 r941_prom_sup_g5014; do \
        test -f "${dest}/${m}/pileup.pt"; test -f "${dest}/${m}/full_alignment.pt"; \
    done
