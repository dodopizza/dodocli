# Команда: `export` 📤

Выгружает манифест `DodoAppService` без служебных полей: только `apiVersion`, `kind`, `metadata.name`, метка `app.kubernetes.io/name` и `spec`. Такой файл можно положить в репозиторий или перенести в другой namespace/кластер командой [`dodo app import`](import.md).

## Использование

```bash
dodo app export [service] [flags]
```

## Флаги

| Флаг | Сокращение | Тип | Описание |
| :--- | :--- | :--- | :--- |
| `--namespace` | `-n` | `string` | Неймспейс сервиса. |
| `--context` | `-c` | `string` | Контекст Kubernetes. |
| `--output` | `-o` | `string` | Путь к файлу для сохранения манифеста. Без флага манифест печатается в stdout. |

## Примеры

### Экспорт манифеста в stdout

```bash
dodo app export my-service -n my-namespace -c dev-context
```

### Экспорт манифеста в файл

```bash
dodo app export my-service -n my-namespace -c test-context -o my-service.yaml
```

### Перенос сервиса в другой namespace

```bash
dodo app export my-service -n my-namespace -o my-service.yaml
dodo app import -f my-service.yaml -n my-namespace-test
```
