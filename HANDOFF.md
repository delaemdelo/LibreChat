# HANDOFF — итоги сессии (декабрь 2026)

> Рабочий журнал по проекту LibreChat и связанным задачам.
> Актуально для окружения GitBox (`/workspace`).

---

## 1. Патч: поддержка загрузки .jrxml в LibreChat

### Проблема
При загрузке файла `0_passport_106.jrxml` в агента LibreChat появлялась ошибка:

    Unable to determine file type for: 0_passport_106.jrxml

### Причина
Клиентская валидация `validateFiles()` (`client/src/utils/files.ts`) вызывает
`inferMimeType()` (`packages/data-provider/src/file-config.ts`). Браузер для
неизвестных расширений отдаёт пустой MIME или `application/octet-stream`, а
расширения `jrxml` не было в словаре `codeTypeMapping` → функция возвращала
пустую строку → загрузка блокировалась ещё до отправки на сервер.

### Решение
Одна строка в `packages/data-provider/src/file-config.ts` (словарь `codeTypeMapping`):

```ts
jrxml: 'application/xml', // .jrxml - JasperReports report template (XML-based)
```

Коммит: `a94660383` — `fix: support .jrxml uploads (map to application/xml)`

### Проверка
- `inferMimeType('0_passport_106.jrxml','')` → `application/xml` ✅
- Строка `jrxml:"application/xml"` присутствует в собранном бандле
  `client/dist/assets/chat-boot.*.js` ✅

---

## 2. Форки на GitHub (аккаунт delaemdelo)

| Форк | Апстрим | Состояние |
|---|---|---|
| `delaemdelo/LibreChat` | `LibreChat-AI/LibreChat` | main = `a94660383` (с патчем .jrxml) |
| `delaemdelo/JasperReportsIntegration` | `daust/JasperReportsIntegration` | чистый апстрим `f33f919` |

Ветка `fix/jrxml-upload` после успешного мерджа удалена (локально и на GitHub).
Мерж в апстрим LibreChat-AI НЕ делался (по решению владельца).

### URL клонирования
```
https://github.com/delaemdelo/LibreChat.git
https://github.com/delaemdelo/JasperReportsIntegration.git
```

---

## 3. Сборка LibreChat (проверенная процедура)

Порядок сборки монорепо (важна последовательность зависимостей):

```bash
npm install                       # в корне
# в каждом пакете ниже: может понадобиться devDep "unrun" (см. 3.1)
cd packages/data-provider && npm run build
cd packages/client         && npm run build
cd packages/chat           && npm run build
cd client                  && npm run build   # Vite, финальный бандл
```

### 3.1 Нюанс: tsdown требует `unrun`
Конфиг-лоадер tsdown при Node < 22 использует `unrun`, которого нет в
package.json пакетов. Ставить локально без сохранения:

```bash
npm install --no-save -D unrun
```

(в форк этот chore-коммит НЕ включён — только локальная надобность)

### 3.2 Docker
Официальный `docker-compose.yml` тянет готовый образ
`registry.librechat.ai/librechat-ai/librechat-dev:latest` — он БЕЗ патча.
Для патченной версии собирать свой образ:

```yaml
# docker-compose.override.yml
services:
  api:
    image: librechat-local:latest
    build: { context: ., dockerfile: Dockerfile }
```
```bash
docker compose build api && docker compose up -d
```

---

## 4. Окружение GitBox

| Компонент | Значение |
|---|---|
| Node.js | **v22.24.0** (NodeSource; был 20 — обновлён, т.к. pre-commit хук `scripts/sort-imports.mts` требует Node ≥ 22 для `.mts`) |
| Java | системная 21 (`/usr/bin/java`); **JDK 17 (Temurin) в `/opt/jdk-17`** — для Gradle 7.6.4 |
| Токены | `GITHUB_ACCESS_TOKEN` (аккаунт `delaemdelo`, валиден), `GITEA_ACCESS_TOKEN` (есть, сервер не указан) |

Pre-commit хук (husky + lint-staged + sort-imports) работает на Node 22,
`--no-verify` больше не нужен.

---

## 5. JasperReportsIntegration (JRI)

- Назначение: мост JasperReports ↔ Oracle DB / Oracle APEX
  (jri.war в Tomcat + PL/SQL пакет `XLIB_JASPERREPORTS`).
- Сборка: `JAVA_HOME=/opt/jdk-17 ./gradlew build -x test`
  (Gradle 7.6.4 несовместим с Java 21 — `major version 65`).
- Артефакты сохранены в `/workspace/jri-build/`:
  - `jri-3.0.0-jasper-7.0.1.war` (76 МБ, Tomcat 9)
  - `jri-3.0.0.jar` (60 КБ)
  - `jri-3.0.0-jasper-7.0.1.zip` / `.tar` (полные дистрибутивы)
- Связь с задачей: `.jrxml` — как раз шаблоны JasperReports, которые
  этот сервис исполняет.

---

## 6. Схема обновления форка (ручной режим — выбранное решение)

```bash
cd /workspace/LibreChat
git remote add upstream https://github.com/LibreChat-AI/LibreChat.git  # один раз
git checkout main
git pull --ff-only upstream main
git push origin main
```

Автосинхронизация (GitHub Actions `gh repo sync` по cron) рассмотрена,
но отложена: владелец предпочитает обновлять вручную с просмотром результатов.
Ограничение: scheduled Actions в форках останавливаются после 60 дней бездействия.

Рассматривалась также схема «форк в Gitea + upstream GitHub» для локальных
сервисов (GITEA_ACCESS_TOKEN в окружении есть, адрес сервера не задан).

---

## 7. Открытые вопросы / следующие шаги

- [ ] Живое тестирование загрузки `.jrxml` в запущенном LibreChat
- [ ] Решить: PR патча `.jrxml` в апстрим `LibreChat-AI/LibreChat` (полезно сообществу)
- [ ] При необходимости — деплой `jri.war` в Tomcat и связка с Oracle
- [ ] Опционально: зеркало форка в Gitea для локальных сервисов

---

## 8. Дополнения (вторая сессия, 18 декабря)

### 8.1 Форки на GitHub — полный список (аккаунт delaemdelo)

| Форк | Апстрим | Сборка в контейнере |
|---|---|---|
| `delaemdelo/LibreChat` | `LibreChat-AI/LibreChat` | ✅ (см. §3) |
| `delaemdelo/JasperReportsIntegration` | `daust/JasperReportsIntegration` | ✅ Gradle + JDK 17 |
| `delaemdelo/3x-ui` | `MHSanaei/3x-ui` | ✅ Go 1.27.5 + Node 26 |
| `delaemdelo/hiddify-app` | `hiddify/hiddify-app` | ⚠️ не завершена (Flutter ^3.50.1; контейнер перегрузился) |
| `delaemdelo/dbmail` | `dbmail/dbmail` | ✅ autotools; бинарники в `/usr/local/sbin/dbmail-*` |

### 8.2 Требования сборки 3x-ui
- Go **1.27.5** (`/opt/go`), Node **>=26** (поставлен 26.15.1 через NodeSource)
- Порядок: `cd frontend && npm install && npm run build` (Vite кладёт бандл в
  `internal/web/dist/`) → `go build -o x-ui .` (фронт встраивается через go:embed)
- Бинарник ~115 МБ; артефакты сборки после проверки удалены (`git clean -fdX`)

### 8.3 Требования сборки dbmail
- Зависимости: libgmime-3.0-dev, libglib2.0-dev, libsqlite3-dev, libssl-dev,
  libmhash-dev, libevent-dev, libzdb-dev, libsieve2-dev
- `./configure --prefix=/usr/local && make -j && make install`
- Внимание: configure/autoreconf изменяет отслеживаемые файлы (aclocal.m4,
  config/*) — после сборки чистить `git checkout -- . && git clean -fdX`

### 8.4 hiddify-app — что осталось сделать
- Flutter SDK ^3.50.1 (клонировать stable в ~/develop/flutter)
- `git submodule update --init` (hiddify-core)
- `make linux-prepare` → `flutter build linux`
- Форк создан, клон удалён из /workspace

### 8.5 Окружение — итог
- Node **26.15.1** (NodeSource; для LibreChat достаточно >=22)
- Go **1.27.5** в `/opt/go`
- JDK 17 (Temurin) в `/opt/jdk-17` — переустанавливать при пересоздании контейнера
- Все клоны в /workspace почищены от артефактов (`git clean -fdX`), фетч выполнен

---

## Обновление 2026-12-25: мерж апстрима (эра v0.9.0-rc1)

- Мерж `upstream/main` (469 коммитов, апстрим влит в dev v0.9.0-rc1) → merge-коммит `8633eaef5f`, **без конфликтов**. Патч `.jrxml` (file-config.ts:435) уцелел.
- Сборка проверена целиком: data-provider → data-schemas → api → client-package → chat → client (Vite) — все шаги ✅.
- **Node для сборки: `/opt/node24/bin` (v24.13.1)** — системный Node 20 ломает tsdown (`Failed to import module "unrun"`) и husky-хуки. После пересоздания клона Node 22+ ставить заново (см. §4).
- Pre-push хук требует `origin/dev`, которого в форке нет → `git push --no-verify` (bypass задокументирован самим хуком).
- Сборка клиента: `NODE_OPTIONS=--max-old-space-size=3072` (машине 4 ГБ RAM хватает).

---

## Схема веток форка (с 2026-12-25)

| Ветка | Что это | Синхронизация |
|---|---|---|
| `main` | чистое зеркало `upstream/main` (+1 CI-коммит с workflow) | reset на upstream/main |
| `rc` | чистое зеркало `upstream/dev` (линия rc-релизов) | reset на upstream/dev |
| `dd` | **вся наша разработка**: upstream/dev + патчи | мерж из main/rc + патчи |

Образы GHCR: `ghcr.io/delaemdelo/librechat:{main,rc,dd}` — переключение
инстанса `ai.delaemdelo` одной строкой `image:` в docker-compose.override.yml.
Ветка `release` упразднена (вливалась в `dd`).

## Локальная сборка образов (вариант В) — с 2026-12-25

### Реестр
- Docker registry встроен в Gitea: `gitea.delaemdelo.com/dd/<имя>` (org `dd`).
- Docker login: `docker login gitea.delaemdelo.com -u ai` — токен из `/root/.secrets.env` (`GITEA_ACCESS_TOKEN`, юзер `ai`, права `read:package`+`write:package`).
- Retention: правило в org dd → Settings → Packages (Container): keep 1 + keep `^(main|rc|dd)$`, remove `^sha256:|-([0-9a-f]{7,40})$`. Форс-прогон: admin → Monitoring → Cron Tasks → cleanup_rules → Run now.
  **Решение (2026-12-30): keep 1 — осознанная норма.** Откатный образ в registry не храним: откат = пересборка из git по BUILD_COMMIT (записан в HANDOFF и в метках образа, `docker inspect`), ~15–20 мин с нуля / 2–3 мин с кэшем agentbox. Локальные старые образы на ai и agentbox можно удалять сразу после выкладки новой версии.

### Дисковая политика хостов (2026-12-30)
- **agentbox** — сборочная машина: здесь живут git-клоны, Node 24 и build cache
  (кэш ускоряет пересборку до 2–3 мин; старые слои чистить `docker builder prune -f`).
- **ai.delaemdelo (prod)** — только исполнение: локальные образы = ровно то, что
  требует работа последней выложенной сборки (сам образ + инфраструктурный стек
  из compose). Никаких сборок, build cache и старых версий.
  - `compose pull` не удаляет прежний тег — после деплоя старый образ снимать
    руками: `docker rmi gitea.delaemdelo.com/dd/librechat:<старый.тег>`.
  - Откат = `docker pull` из Gitea (если тег ещё там) либо пересборка из git
    по BUILD_COMMIT (см. решение по retention выше).
  - Проверка лишнего: `docker images` (сравнить с `docker ps --format {{.Image}}`),
    `docker system df`, `docker builder du`.

### Сборка LibreChat на agentbox (Docker 29.x из репо docker.com)
```bash
cd /root/repos/LibreChat
# патч Dockerfile: npm prune -> npm ci --omit=dev (npm prune зависает на workspaces!)
sed 's/npm prune --omit=dev --no-audit --no-fund/npm ci --omit=dev --no-audit --no-fund/' Dockerfile > /tmp/Dockerfile.dd

docker build \
  --build-arg NODE_MAX_OLD_SPACE_SIZE=2048 \
  --build-arg BUILD_COMMIT=$(git rev-parse HEAD) \
  --build-arg BUILD_BRANCH=dd/<ветка> \
  --build-arg BUILD_DATE=$(date -u +%Y-%m-%dT%H:%M:%SZ) \
  -t gitea.delaemdelo.com/dd/librechat:<версия>.dd \
  -f /tmp/Dockerfile.dd .

docker push gitea.delaemdelo.com/dd/librechat:<версия>.dd
```
- Тег = версия из package.json **буквально, с `v`**: `v0.9.0-rc1.dd` (НЕ `0.9.0-rc1.dd` — такой тег 2026-12-28 породил дубль в registry). Скользящие теги веток — пока не используем.
- BUILD_COMMIT/BUILD_BRANCH/BUILD_DATE обязательны: видны в UI About и доказывают, что сборка наша (хэш есть только в форке).
- Сборка ~15–20 мин чистая, ~2–3 мин с кэшем; фронтенд ест ~2 ГБ heap (лимит задан build-arg'ом).

### Push форка — pre-push hook апстрима (проверено 2026-12-28)
Хук `.husky/pre-push` гоняет статик-проверки перед push. Три нюанса:
1. Нужен Node 22+ (скрипт `scripts/pre-push.mts`, type-stripping): системный Node 20 падает с `ERR_UNKNOWN_FILE_EXTENSION`. На agentbox: `export PATH=/opt/node24/bin:$PATH`.
2. Нужна база для diff (в форке нет ветки dev): `LIBRECHAT_PRE_PUSH_BASE=upstream/dev`.
3. После merge апстрима сначала `npm install && npm run build:packages`, иначе TS-проверка хука валится на новых пакетах (устаревший dist workspace-пакетов).

Итоговая команда:
```bash
PATH=/opt/node24/bin:$PATH LIBRECHAT_PRE_PUSH_BASE=upstream/dev git push origin dd
```

### Переключение ai.delaemdelo (вручную)
```bash
docker login gitea.delaemdelo.com -u ai          # токен ai
# в docker-compose.override.yml: image: gitea.delaemdelo.com/dd/librechat:<версия>.dd
docker compose pull && docker compose up -d
docker compose logs -f api
```
- Проверка подлинности: Settings → About → Commit = `git rev-parse HEAD` нашего клона.
- Перед обновлением на мажор: mongodump + сверить .env с .env.example + UPGRADING.md.

### Проверено 2026-12-25
- main (v0.8.9) → `0.8.9.dd` → задеплоено на ai.delaemdelo, все MCP (192 инструмента) работают.

### Решение по v0.9.0 (2026-12-25)
- rc1 в прод НЕ ставим: релизу сутки, миграции Mongo необратимы, баги MCP-подсистемы (наш главный сценарий — 7 серверов / 192 инструмента).
- Ждём стабильный v0.9.0 в upstream/main (~середина января).
- План перехода: дождаться release → синхронизировать main/rc/dd → собрать 0.9.0.dd → тест на копии mongodump → только потом прод.
