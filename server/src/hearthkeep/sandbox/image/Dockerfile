# Hearthkeep's Python sandbox. Built by `hearthkeep sandbox build --data <data>`; the tag
# is a hash of this folder, so any change here names a new image.
FROM python:3.13-slim-bookworm@sha256:f0fa218d5b06f9b9235024fa061cde2cb141f726de52134471053d2d9b5324a3

ENV PIP_DISABLE_PIP_VERSION_CHECK=1 PIP_NO_INPUT=1
COPY requirements.txt /tmp/requirements.txt
RUN pip install --no-cache-dir --only-binary=:all: --require-hashes -r /tmp/requirements.txt \
    && rm /tmp/requirements.txt

RUN useradd --uid 10001 --create-home hk

COPY hk_entry.py /opt/hk/hk_entry.py
COPY hk /opt/hk/hk
COPY tests /opt/hk/tests
RUN chown -R root:root /opt/hk && chmod -R u=rwX,go=rX /opt/hk

ENV PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=/opt/hk PYTHONUNBUFFERED=1 LANG=C.UTF-8
WORKDIR /tmp
USER 10001:10001
ENTRYPOINT ["python", "-I", "-B", "/opt/hk/hk_entry.py"]
