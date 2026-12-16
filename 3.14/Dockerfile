FROM ghcr.io/astral-sh/uv:0.13.15 AS uv

FROM python:3.14.11
COPY --from=uv /uv /uvx /bin/
