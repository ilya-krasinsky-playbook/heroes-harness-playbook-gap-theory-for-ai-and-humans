# Как установить и проверить комплект на Mac и Windows

Комплект помогает сформулировать задачу через JTBD, определить критерии успеха и показать результат для проверки. Это инструкции и примеры для ИИ-агента, а не программа, которая автоматически гарантирует правильный ответ. Подойдут Codex или Claude Code; для самого комплекта Beads, Python и доступ к внутренним сервисам не нужны.

Ниже — установка **в отдельную новую папку**, чтобы не перезаписывать файлы существующего проекта. Нужны интернет, Git и установленный Codex или Claude Code с доступной учётной записью. Если Git ещё не установлен, следуйте [официальной инструкции Git](https://git-scm.com/install/). Инструкции ниже рассчитаны на терминал macOS или Windows PowerShell соответственно. Для WSL используйте терминал и установку инструментов внутри WSL; пути и домашняя папка там будут Linux, а не Windows.

## 1. Установите нужный ИИ-инструмент

Выберите тот, которым пользуетесь; устанавливать оба не обязательно:

- **Codex:** [установка и вход](https://learn.chatgpt.com/docs/codex/cli). Поддерживаются macOS и Windows; на Windows можно использовать и нативный запуск, и WSL.
- **Claude Code:** [установка и вход](https://code.claude.com/docs/en/setup). Поддерживаются macOS и Windows; Claude Code можно запускать на Windows напрямую или внутри WSL.

Откройте новый терминал и проверьте `git --version`, а также `codex --version` или `claude --version`. Если команда не найдена, сначала завершите установку по ссылке для своей системы.

## 2. Скачайте комплект и создайте отдельный проект

### Mac: Терминал

Скопируйте блок целиком. Он создаст `~/heroes-outcome-demo`, скачает публичный репозиторий в подпапку `source`, а готовый к работе отдельный проект — в `project`. Если `~/heroes-outcome-demo` уже существует, блок остановится; выберите другое имя папки и замените его в блоке и в команде `cd` ниже.

```bash
(
  set -e
  task_dir="$HOME/heroes-outcome-demo"
  if [ -e "$task_dir" ]; then
    printf 'Папка уже существует: %s\nВыберите другое имя.\n' "$task_dir"
    exit 1
  fi
  mkdir "$task_dir"
  git clone https://github.com/ilya-krasinsky-playbook/heroes-harness-playbook-gap-theory-for-ai-and-humans.git "$task_dir/source"
  mkdir "$task_dir/project"
  cp -R "$task_dir/source/packages/outcome-review/.agents" "$task_dir/project/.agents"
  cp -R "$task_dir/source/packages/outcome-review/heroes_harness" "$task_dir/project/heroes_harness"
  printf 'Готово. Проект: %s/project\n' "$task_dir"
)
```

Для **Claude Code** дополнительно выполните команду ниже: она создаст `.claude/skills` и `.claude/agents` из файлов комплекта. Если `.claude` уже существует, команда откажется от копирования.

```bash
if [ -e "$HOME/heroes-outcome-demo/project/.claude" ]; then
  printf 'Папка .claude уже существует; проверьте её вручную.\n'
else
  cp -R "$HOME/heroes-outcome-demo/project/.agents" "$HOME/heroes-outcome-demo/project/.claude"
fi
```

Откройте проект в терминале:

```bash
cd "$HOME/heroes-outcome-demo/project"
```

### Windows: PowerShell

Откройте **PowerShell** и скопируйте блок целиком. Он создаст папку `heroes-outcome-demo` в вашей домашней папке. Если она уже существует, выполнение остановится; замените имя на новое и в блоке, и в команде `Set-Location` ниже.

```powershell
$taskDir = Join-Path $HOME 'heroes-outcome-demo'
if (Test-Path -LiteralPath $taskDir) {
    throw "Папка уже существует: $taskDir. Выберите другое имя."
}
New-Item -ItemType Directory -Path $taskDir -ErrorAction Stop | Out-Null
$source = Join-Path $taskDir 'source'
$project = Join-Path $taskDir 'project'
git clone https://github.com/ilya-krasinsky-playbook/heroes-harness-playbook-gap-theory-for-ai-and-humans.git $source
if ($LASTEXITCODE -ne 0) { throw 'Не удалось скачать репозиторий. Проверьте Git и интернет.' }
New-Item -ItemType Directory -Path $project -ErrorAction Stop | Out-Null
$pack = Join-Path $source 'packages/outcome-review'
Copy-Item -LiteralPath (Join-Path $pack '.agents') -Destination (Join-Path $project '.agents') -Recurse -ErrorAction Stop
Copy-Item -LiteralPath (Join-Path $pack 'heroes_harness') -Destination (Join-Path $project 'heroes_harness') -Recurse -ErrorAction Stop
Write-Host "Готово. Проект: $project"
```

Для **Claude Code** дополнительно выполните этот блок. Если `.claude` уже существует, он остановится без перезаписи:

```powershell
$project = Join-Path (Join-Path $HOME 'heroes-outcome-demo') 'project'
$claudeDir = Join-Path $project '.claude'
if (Test-Path -LiteralPath $claudeDir) { throw 'Папка .claude уже существует; проверьте её вручную.' }
Copy-Item -LiteralPath (Join-Path $project '.agents') -Destination $claudeDir -Recurse -ErrorAction Stop
```

Откройте проект:

```powershell
Set-Location (Join-Path (Join-Path $HOME 'heroes-outcome-demo') 'project')
```

### Важное про существующий проект

Команды выше рассчитаны на новую папку. Для уже работающего проекта сначала сравните имеющиеся `.agents`, `.claude` и `heroes_harness` с файлами комплекта. Не заменяйте существующие файлы автоматически: в них могут лежать ваши настройки и материалы. Сохраняйте структуру: скиллы и агенты — внутри соответствующей папки инструмента, `heroes_harness` — в корне проекта. Обращения скиллов к другим файлам зависят от этого расположения.

## 3. Проверьте, что инструмент видит скиллы

В открытом терминале проекта запустите **`codex`** или **`claude`**, войдите в аккаунт, если появится запрос, и начните новую сессию. Для Codex можно открыть `/skills` и найти `frame-task-as-jtbd`, `define-success-criteria` и `0-user-see-output-in-chat-to-review`; для Claude Code — `/skills`. Если скилл не появился, проверьте расположение папок, начните новую сессию и попросите инструмент прочитать его `SKILL.md` по имени и пути.

Попробуйте такой запрос:

> Используй frame-task-as-jtbd, define-success-criteria и 0-user-see-output-in-chat-to-review. Часть участников начинает регистрацию на мастерскую, но не завершает её. Помоги сформулировать задачу и проверяемые критерии, покажи пример результата для обсуждения. Данных о числах и причинах у нас пока нет; не придумывай их.

В ответе проверьте, что агент назвал желаемый результат, дал проверяемые критерии и не объявил причину или процент потерь установленными фактами. Попросите его указать, какие файлы он прочитал. Обнаружение названия скилла не доказывает правильность его применения: оценивайте сам ответ. Отдельных агентов можно использовать, только если ваша среда поддерживает делегирование; иначе их инструкции можно прочитать как роли в одном диалоге, не называя такую проверку независимой.

## Что проверено и где искать помощь

Проверено на macOS с Codex CLI 0.167.0: в новой пустой папке скопированы `.agents` и `heroes_harness`, затем Codex прочитал три скилла, обе роли и YAML и применил их к учебной задаче о регистрации. Он не выдумал причину потерь и отклонил пример с неподтверждённым числом. Отдельные агенты в этом прогоне не запускались: их инструкции были прочитаны основным агентом.

Запуск в Windows и в Claude Code пока не проверен: инструкции для них составлены по документации соответствующих инструментов и требуют отдельного теста. Наличие двух разделов в документе само по себе не доказывает работу в обеих средах. Возможности отдельных версий Codex и Claude могут различаться.

Справка: [как Codex находит скиллы](https://learn.chatgpt.com/docs/build-skills), [скиллы Claude Code](https://code.claude.com/docs/en/skills), [агенты Claude Code](https://code.claude.com/docs/en/sub-agents), [Codex на Windows](https://learn.chatgpt.com/docs/windows/windows-sandbox).
