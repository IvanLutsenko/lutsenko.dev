# CLAUDE.md — lutsenko.dev

Личный сайт-портфолио (спикер, Android Tech Lead). Чистая статика, без сборки.

## Деплой и домен ⚠️ (главная пастка)

- Боевой домен: **https://lutsenko.dev** (куплен в Cloudflare). Хостинг — **Cloudflare Workers** (static assets), Worker `lutsenko-dev`, с 2026-12-16; до этого был Netlify. Собирается Workers Builds из `master` этой репы по `wrangler.jsonc`; что не выкладывать — в `.assetsignore`. http→https — «Always Use HTTPS» зоны, www→apex — Redirect Rule в Cloudflare. `/plugins.html` отдаёт 307 на `/plugins` (так Cloudflare обрабатывает `.html`).
- Старый домен **ivan.nullptr.party** обслуживает чужой Netlify-сайт (аккаунт друга). Он целиком уходит 301 на lutsenko.dev с сохранением пути через `_redirects` (старые QR и ссылки на `res/**` живут). Первое правило — исключение для `google30cbb34ab6d9dcc3.html` (подтверждение Search Console для старого хоста): его и правило 301 не удалять и не менять местами. Правила только для `https://` — держатся на том, что Netlify сам отдаёт http→https 301 (проверено 2026-12-11). Cloudflare такой `_redirects` (абсолютные URL) отвергает, поэтому команда деплоя в Workers Builds удаляет его перед `wrangler deploy`; в репе файл остаётся.
- После переноса репы сайт друга не пересобирается и живёт последним деплоем: правки `_redirects` до ivan.nullptr.party **не доходят**. Менять его поведение — только через владельца того сайта.
- Репозиторий: `github.com/IvanLutsenko/lutsenko.dev` (перенесён из `nullptr-party/IvanLutsenko.github.io`, GitHub редиректит старый адрес; локальная папка всё ещё `~/IvanLutsenko.github.io`). GitHub Pages не используется — адреса `*.github.io` сайт не отдают.
- **Все абсолютные URL** (`og:image`, `og:url`, `twitter:image`, `canonical`, JSON-LD `url`/`image`) обязаны указывать на `https://lutsenko.dev`, иначе картинки/превью уходят через редирект или отдают 404 и в соцсетях не показываются.
- Домены (lutsenko.dev, www) — custom domains Worker'а в `wrangler.jsonc`; DNS-записи для них Cloudflare ведёт сам.
- Деплой: push в `master` → Workers Builds выкладывает за 1–2 мин (команда деплоя: `rm -f _redirects && npx wrangler deploy`). Проверять изменения на lutsenko.dev.
- Telegram/соцсети агрессивно кешируют OG-превью. Принудительно обновить — прогнать ссылку через `@WebpageBot` в Telegram.

## Структура

- `index.html` — вся главная страница: разметка + CSS (`<style>`) + JS (`<script>`) инлайном. Внешних css/js нет, билда нет — правится напрямую.
- `plugins.html` — подстраница про маркетплейс `awac-ai-agent-plugins`, устроена так же (инлайн CSS/JS, три языка).
- `side-projects.html` — подстраница «Поделки», устроена так же; картинки в `res/side-projects/`. Список поделок и вводная повторены блоком `#side-projects` на `index.html`: меняешь там — меняй и тут.
- Меню одинаковое на `index.html`, `plugins.html` и `side-projects.html`: те же четыре ссылки в том же порядке, меняешь одну — меняй все. Якоря внутри подстраницы в меню не ставить.
- `res/` — ассеты: картинки, PDF, шрифты и **самодостаточные презентации** (`ci-cd-lovestory*.html`, `crashlytics-talk.html`, `beetech-2026-pitch.html`) — каждая отдельный HTML-файл.
- В корне — favicon-набор, `site.webmanifest`.

## Версии плагинов на `plugins.html` — генерируются ⚠️

- Теги `tag-ver` и `tag-target` помечены `data-plugin="<id>"` и **правятся скриптом, не руками**: `scripts/sync-plugins.py` читает `.claude-plugin/marketplace.json` и `.agents/plugins/marketplace.json` из репы плагинов и переписывает их. Ручная правка переживёт до первого прогона.
- Прогоняет `.github/workflows/sync-plugins.yml`: по расписанию (ежечасно; GitHub задерживал суточный cron на 7–10 часов), по `workflow_dispatch` и на пуш в `master`. Коммитит от `github-actions[bot]` встроенным `GITHUB_TOKEN` — секретов и PAT не нужно, поэтому экшен и живёт здесь, а не в репе плагинов.
- Источник правды — **опубликованный** манифест на GitHub. Пока релиз плагина не запушен, сайт честно показывает старую версию.
- Всё остальное на странице — рукописная проза на трёх языках, скрипт её не трогает, а **проверяет**: появился плагин в манифесте — прогон падает, карточку и текст заводить руками.
- **Число плагинов пиши цифрой** («11 plugins», «11 плагинов», «11 плагінів») — скрипт переписывает его из манифеста, как версии. Число словом («ten plugins», «десять плагинов») валит прогон: оно бы молча устарело. Любое «N plugins / плагинов / плагінів» на этих двух страницах скрипт считает общим числом и перепишет — другое количество плагинов формулируй иначе («в трёх из них…»).
- Локально: `python3 scripts/sync-plugins.py --check` (только проверка) или `--local ../awac-ai-agent-plugins` (без сети).

## Трёхъязычность (en / uk / ru)

- Контент дублируется на 3 языках через атрибут `data-lang="en|uk|ru"`. Активный язык помечается классом `.active`; правило `[data-lang]:not(.active){display:none !important}` скрывает остальные.
- Переключатель — JS внизу `index.html`: хранит выбор в `localStorage` (`preferredLanguage`), дефолт `en`, обновляет `<html lang>`.
- **Добавляя любой текст — давай сразу все 3 языка** (en идёт первым и с `class="active"`). Иначе на части языков блок будет пустым.

## Галерея видео

- Карточка: `<div class="video-placeholder" data-video-id="<ID>" role="button" tabindex="0" aria-label="...">` с превью как `background-image` (`https://img.youtube.com/vi/<ID>/maxresdefault.jpg`).
- JS лениво подменяет плейсхолдер на `<iframe>` по клику и по Enter/Space (карточки доступны с клавиатуры).
- Новое видео = новая `.video-card` по образцу существующих + три языка + `aria-label`. Проверь, что превью отдаётся 200 (`maxresdefault.jpg`).

## Git / коммиты

- Личный репозиторий → сообщения свободные, imperative mood, English. Без AI-атрибуции (см. `~/CLAUDE.md`).
- `.claude/` не коммитить (в `.gitignore`).
- Коммитить и пушить только по явной просьбе.
