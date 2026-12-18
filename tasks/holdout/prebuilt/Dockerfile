# Holdout's own image plus Node.js 22 and the Codex CLI, built on GitHub where Docker has a normal root.
# Rootless podman with a single user ID (no subuid range) can't build holdout's image or install packages
# when a run starts, so the cluster downloads this finished image instead. Codex is already installed,
# so Harbor installs nothing in the agent boxes (it skips its install when `codex` is on the PATH).
# Built by .github/workflows/holdout-image.yml; holdout-base is task/environment/Dockerfile.
FROM holdout-base
SHELL ["/bin/bash", "-c"]

# ripgrep: one of the tools Harbor installs for Codex
RUN apt-get update && apt-get install -y --no-install-recommends ripgrep && rm -rf /var/lib/apt/lists/*

# Node.js 22 through nvm and the Codex CLI, as Harbor's own Codex install does it,
# then links node and codex into /usr/local/bin as Harbor does
RUN curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.2/install.sh | bash \
 && . ~/.nvm/nvm.sh \
 && nvm install 22 && nvm alias default 22 \
 && npm install -g @openai/codex@latest \
 && ln -sf "$(which node)" /usr/local/bin/node \
 && ln -sf "$(which codex)" /usr/local/bin/codex \
 && codex --version
