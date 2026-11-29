# StaticJinjaPlus Docker Port

Этот репозиторий содержит Dockerfile для сборки образов [StaticJinjaPlus](https://github.com/MrDave/StaticJinjaPlus).

## Как собрать образ

### На основе Ubuntu (полный образ)

```bash
docker build -t myuser/static-jinja-plus:ubuntu -f Dockerfile.ubuntu --build-arg SJP_VERSION=0.1.1 .
```

### На основе Python-slim (компактный образ)

```bash
docker build -t myuser/static-jinja-plus:slim -f Dockerfile.slim --build-arg SJP_VERSION=0.1.1 .
```
