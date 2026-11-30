# Команда: `import` 📥

Применяет манифест `DodoAppService` из файла (YAML или JSON) или из stdin. Файл можно получить командой [`dodo app export`](export.md) или написать вручную — подойдут любые манифесты без служебных полей.

Если сервиса в целевом неймспейсе нет — он создаётся через server-side apply. Если сервис уже есть — `spec` обновляется JSON-патчем `replace /spec`: `spec` становится ровно таким, как в манифесте, поля, убранные из манифеста, удаляются. Объект при этом сохраняет свой UID. Namespace в файле не используется — целевой неймспейс задаётся флагом `--namespace`.

## Использование

```bash
dodo app import -f <file> -n <namespace> [flags]
dodo app import -f - -n <namespace> [flags]   # читать манифест из stdin
```

## Флаги

| Флаг | Сокращение | Тип | Описание |
| :--- | :--- | :--- | :--- |
| `--file` | `-f` | `string` | Путь к файлу манифеста (YAML или JSON) или `-` для чтения из stdin. Обязателен. |
| `--namespace` | `-n` | `string` | Целевой неймспейс. |
| `--context` | `-c` | `string` | Контекст Kubernetes. |
| `--yes` | `-y` | `bool` | Пропустить подтверждение. |

## Примеры

### Импорт манифеста в целевой неймспейс

```bash
dodo app import -f my-service.yaml -n my-namespace-test -c dev-context
```

### Перенос сервиса между кластерами

```bash
dodo app export my-service -n my-namespace -c dev-context -o my-service.yaml
dodo app import -f my-service.yaml -n my-namespace -c test-context -y
```

### Перенос манифеста по пайпу, без промежуточного файла

```bash
dodo app export my-service -n my-namespace -c dev-context | dodo app import -f - -n my-namespace-test -c dev-context
```

## Что проверяется перед применением

- `kind` равен `DodoAppService`, `apiVersion` равен `k8s.paas.dodois.io/v1`;
- `metadata.name` заполнен и является корректным именем сервиса;
- `spec.workloads.deployments` содержит хотя бы один deployment.

Если spec совпадает с текущим состоянием сервиса, команда сообщит `no changes detected` и ничего не применит. Обновление существующего сервиса выполняется только когда тот находится в статусе `Running` — идущий релиз не прерывается.
