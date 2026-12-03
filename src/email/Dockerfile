# Copyright The OpenTelemetry Authors
# SPDX-License-Identifier: Apache-2.0


FROM docker.io/library/ruby:4.0.5-alpine3.22@sha256:fae3127404cb61d6897d7eed08e65ec7ccc96ba0542dc7c44712efa9b2ef78f0 AS builder

COPY ./src/email/Gemfile Gemfile
COPY ./src/email/Gemfile.lock Gemfile.lock

RUN apk update && \
    apk add make gcc musl-dev gcompat && \
    bundle install

FROM docker.io/library/ruby:4.0.5-alpine3.22@sha256:fae3127404cb61d6897d7eed08e65ec7ccc96ba0542dc7c44712efa9b2ef78f0

# Patch CRITICAL CVEs (CVE-2026-33210 in json, CVE-2026-42257 in net-imap) and remove old default specs
RUN gem update --default json && \
    gem update net-imap && \
    rm -f /usr/local/lib/ruby/gems/4.0.0/specifications/default/json-2.18.0.gemspec \
          /usr/local/lib/ruby/gems/4.0.0/specifications/json-2.18.0.gemspec \
          /usr/local/lib/ruby/gems/4.0.0/specifications/net-imap-0.6.2.gemspec

COPY --from=builder /usr/local/bundle/ /usr/local/bundle/

WORKDIR /email_server

COPY ./src/email/views/ views/

COPY ./src/email/Gemfile Gemfile
COPY ./src/email/Gemfile.lock Gemfile.lock
COPY ./src/email/email_server.rb email_server.rb

ARG EMAIL_PORT=6060
EXPOSE ${EMAIL_PORT}
ENTRYPOINT ["bundle", "exec", "ruby", "email_server.rb"]
