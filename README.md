# aegis-apps

Приложения, которые запускает [Aegis Platform](https://github.com/adanenov/aegis-platform).

Одна папка `apps/<имя>/` с файлом `values.yaml` = одно приложение. Через несколько минут после коммита
ArgoCD запускает его на `http://<имя>.aegis.localhost:8080`.

```yaml
image:
  repository: ghcr.io/stefanprodan/podinfo
  tag: "7.1.0"        # latest запрещён
port: 9898            # от 1024
# Ниже необязательное
healthPath: /readyz
env:
  LOG_LEVEL: info
database:
  enabled: true       # PostgreSQL, адрес придёт в переменной DATABASE_URL
```

Все поля: [values.yaml](https://github.com/adanenov/aegis-platform/blob/main/gitops/charts/app/values.yaml) и
[допустимые значения](https://github.com/adanenov/aegis-platform/blob/main/gitops/charts/app/values.schema.json).

- Образ должен быть публичным и работать не от root.
- **Репозиторий публичный: пароли и ключи сюда класть нельзя.**
- Если удалить папку, приложение и его база останутся в кластере, но обновляться перестанут.
