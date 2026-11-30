# Команды Dodo App Env

Этот документ описывает, как использовать команды `dodo app env` для управления env-переменными ворклоадов (deployment'ов, job'ов и cronjob'ов) приложения — ресурса `DodoAppService`. Разберем использование на примере, где `namespace` будет `my-namespace` и приложение (`service`) будет `my-service`.

Изменения применяются через CR `DodoAppService`: оператор перерендерит ворклоады после обновления. Установленное значение живёт до следующего деплоя стенда из git, который вернёт спеку к состоянию из репозитория.

## Доступные команды

| Команда | Описание | Документация |
| :--- | :--- | :---: |
| `list` | Показать список переменных окружения. | [Раздел](#-получить-список-переменных) |
| `get` | Показать значение переменной окружения. | [Раздел](#-получить-значение-переменной) |
| `set` | Установить переменную окружения. | [Раздел](#️-установить-переменную) |
| `delete` | Удалить переменную окружения. | [Раздел](#-удалить-переменную) |

---

## Workload

Как и в `dodo app secret`, переменные объявляются у элементов секции `workloads`. Команды по умолчанию работают со всеми элементами сразу, а флаг `--workload` (`-w`) сужает выборку до одного:

- `-w deployment/web`, `-w job/migrator`, `-w cronjob/cleanup` — явное указание. Сокращения: `deploy`/`d`, `j`, `cj`/`c`.
- `-w cleanup` — поиск по имени среди всех типов; если имя встречается у нескольких типов, команда попросит указать тип явно.

Команда работает только с плоскими env-переменными из спеки DodoAppService. Переменные, значения которых приходят из секретов (`envSecrets`), находятся вне скоупа — для них есть `dodo app secret`.

---

## 📋 Получить список переменных

```bash
dodo app env list my-service -n my-namespace
dodo app env list my-service -n my-namespace -w deployment/app-web
```

| Параметр | Описание |
| :--- | :--- |
| `--namespace`, `-n` | пространство имен (Namespace). |
| `--workload`, `-w` | элемент workloads в формате `<kind>/<name>` или `<name>`. |
| `--context`, `-c` | kubectl-контекст. |

## 🔍 Получить значение переменной

```bash
dodo app env get my-service ASPNETCORE_ENVIRONMENT -n my-namespace
dodo app env get my-service DOTNET_PROCESSOR_COUNT -n my-namespace -w deployment/app-web
```

| Параметр | Описание |
| :--- | :--- |
| `--namespace`, `-n` | пространство имен (Namespace). |
| `--workload`, `-w` | элемент workloads в формате `<kind>/<name>` или `<name>`. |
| `--context`, `-c` | kubectl-контекст. |

## ✏️ Установить переменную

Значение можно передать позиционным аргументом, через stdin (значение `-`) или из файла (`--from-file` — содержимое файла становится значением):

```bash
dodo app env set my-service ASPNETCORE_ENVIRONMENT Dev -n my-namespace
echo -n Dev | dodo app env set my-service ASPNETCORE_ENVIRONMENT - -n my-namespace -y
dodo app env set my-service AppSettings__Json -f ./appsettings.json -n my-namespace
```

При чтении из stdin или файла один замыкающий перенос строки отбрасывается, остальное содержимое (включая внутренние переводы строк) попадает в значение как есть. Имя переменной должно состоять из букв, цифр, `-`, `_` и `.`.

Установка перезаписывает текущее значение. Перед применением команда показывает список изменений и спрашивает подтверждение (`-y` — пропустить). Если значение читается из stdin, подтверждение спросить нельзя — команда требует `-y`.

| Параметр | Описание |
| :--- | :--- |
| `--namespace`, `-n` | пространство имен (Namespace). |
| `--workload`, `-w` | элемент workloads в формате `<kind>/<name>` или `<name>`. |
| `--context`, `-c` | kubectl-контекст. |
| `--from-file`, `-f` | взять значение из файла или `-` для stdin (несовместим с позиционным аргументом значения). |
| `--yes`, `-y` | пропустить подтверждение. |

## 🗑 Удалить переменную

```bash
dodo app env delete my-service ASPNETCORE_ENVIRONMENT -n my-namespace
dodo app env delete my-service ASPNETCORE_ENVIRONMENT -n my-namespace -w deployment/app-web
```

Переменная удаляется из `env` всех выбранных ворклоадов. Перед применением запрашивается подтверждение (`-y` — пропустить).

| Параметр | Описание |
| :--- | :--- |
| `--namespace`, `-n` | пространство имен (Namespace). |
| `--workload`, `-w` | элемент workloads в формате `<kind>/<name>` или `<name>`. |
| `--context`, `-c` | kubectl-контекст. |
| `--yes`, `-y` | пропустить подтверждение. |
