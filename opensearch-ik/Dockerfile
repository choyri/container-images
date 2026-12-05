# syntax=docker/dockerfile:1

ARG OPENSEARCH_VERSION=3.10.1

FROM opensearchproject/opensearch:${OPENSEARCH_VERSION}

ARG OPENSEARCH_VERSION

# Both plugins must match the base image version.
RUN set -eux; \
    opensearch-plugin install --batch \
      "https://get.infini.cloud/opensearch/analysis-ik/${OPENSEARCH_VERSION}" \
      "https://get.infini.cloud/opensearch/analysis-stconvert/${OPENSEARCH_VERSION}"
