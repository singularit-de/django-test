FROM ghcr.io/astral-sh/uv:0.13.12 AS uv

FROM python:3.8.20
COPY --from=uv /uv /uvx /bin/
