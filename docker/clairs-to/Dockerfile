# HKU-BAL ClairS-TO v0.5.1 with the environment the wf_somatic_snv_to processes expect.
# Build and push (one amd64 manifest, no attestation index):
#   docker build --platform linux/amd64 --provenance=false -t public.ecr.aws/cirrobio/clairs-to:v0.5.1-cirro.1 docker/clairs-to
#   docker push public.ecr.aws/cirrobio/clairs-to:v0.5.1-cirro.1
FROM hkubal/clairs-to:v0.5.1@sha256:3e9b59ed53b7b9fef1807ded212dff4eecb74f1c759848f33e40ade25107f2fa

ENV CLAIRS_PATH=/opt/bin \
    CLAIR_MODELS_PATH=/opt/micromamba/envs/clairs-to/bin/clairs-to_models \
    CLAIR_DBS_PATH=/opt/micromamba/envs/clairs-to/bin/clairs-to_databases

RUN set -eu; \
    test -f "${CLAIR_MODELS_PATH}/ont_r10_dorado_hac_5khz_v6/pileup_affirmative.pkl"; \
    for db in gnomad.r2.1.af-ge-0.001.sites.vcf.gz dbsnp.b138.non-somatic.sites.vcf.gz 1000g-pon.sites.vcf.gz; do \
        test -f "${CLAIR_DBS_PATH}/${db}"; \
    done
