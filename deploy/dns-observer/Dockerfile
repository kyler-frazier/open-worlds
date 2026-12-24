# dns-observer: stdlib-only Python, no dependencies to audit or keep current.
#
# Sits on the games network as a resolver for world containers. Unlike the
# egress collector this needs no elevated anything: no host namespace, no root,
# no capabilities. It answers UDP on an unprivileged port and compose maps it.
FROM python:3.15-alpine@sha256:13776e2caf0d34b5e76aedb7cec8682d4912b694e2cfda15ec7391124c1d211b
# Stdlib only: the base image's pip, and what it vendors, is never used.
RUN python -m pip uninstall -y pip \
  && apk upgrade --no-cache --timeout 60

WORKDIR /app
COPY resolver.py /app/resolver.py

ENTRYPOINT ["python", "-u", "/app/resolver.py"]
