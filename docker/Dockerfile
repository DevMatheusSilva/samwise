FROM ubuntu:24.04

ARG DEBIAN_FRONTEND=noninteractive
ARG USERNAME=claude
ARG USER_UID=1000
ARG USER_GID=1000

ENV HOME=/home/${USERNAME}
ENV PATH="${HOME}/.local/bin:${PATH}"

RUN apt-get update && apt-get install -y --no-install-recommends \
  bash \
  ca-certificates \
  curl \
  git \
  ripgrep \
  jq \
  less \
  procps \
  && rm -rf /var/lib/apt/lists/*


# Create non-root user
RUN if id ubuntu >/dev/null 2>&1; then \
  userdel -r ubuntu || true; \
  fi \
  && if getent group ${USER_GID}; then \
  EXISTING_GROUP=$(getent group ${USER_GID} | cut -d: -f1); \
  if [ "$EXISTING_GROUP" = "ubuntu" ]; then \
  groupdel ubuntu; \
  fi; \
  fi \
  && groupadd --gid ${USER_GID} ${USERNAME} \
  && useradd \
  --uid ${USER_UID} \
  --gid ${USER_GID} \
  --create-home \
  --shell /bin/bash \
  ${USERNAME}

RUN mkdir -p /workspace \
  && chown ${USERNAME}:${USERNAME} /workspace

USER ${USERNAME}
WORKDIR /workspace

RUN curl -fsSL https://claude.ai/install.sh | bash

CMD ["bash"]