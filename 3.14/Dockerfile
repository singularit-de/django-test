FROM ghcr.io/astral-sh/uv:0.14.0 AS uv

FROM python:3.14.11
COPY --from=uv /uv /uvx /bin/
