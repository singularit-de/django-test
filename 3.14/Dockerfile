FROM ghcr.io/astral-sh/uv:0.13.13 AS uv

FROM python:3.14.10
COPY --from=uv /uv /uvx /bin/
