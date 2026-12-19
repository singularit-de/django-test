FROM ghcr.io/astral-sh/uv:0.14.0 AS uv

FROM python:3.15.3
COPY --from=uv /uv /uvx /bin/
