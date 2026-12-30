FROM node:latest

ENV COREPACK_ENABLE_DOWNLOAD_PROMPT=0

RUN npm install -g npm@latest \
	&& npm install -g corepack \
	&& npm install -g -D wrangler@latest \
	&& corepack enable \
	&& apt-get update \
	&& apt-get -y install --no-install-recommends jq \
	&& apt-get clean \
	&& rm -rf /var/lib/apt/lists/* \
	&& npm cache clean --force

