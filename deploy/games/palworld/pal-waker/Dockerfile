# pal-waker: stdlib-only Python, no dependencies to audit or keep current.
FROM python:3.15-alpine@sha256:13776e2caf0d34b5e76aedb7cec8682d4912b694e2cfda15ec7391124c1d211b
# Stdlib only: the base image's pip, and what it vendors, is never used.
RUN python -m pip uninstall -y pip \
  && apk upgrade --no-cache --timeout 60 \
  && adduser -D -u 10001 waker
WORKDIR /app
COPY waker.py /app/waker.py
USER waker

# The port range is published by the compose service; the process binds ports
# from it dynamically as worlds appear and disappear.
ENTRYPOINT ["python", "-u", "/app/waker.py"]
