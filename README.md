<p align="center"><img src="assets/nordekor-logo.png" width="96" alt="Nordekor"></p>

# Industrial AI · agent systems

Строю проверяемые AI-системы для промышленности и сервиса: human-in-the-loop,
MCP-инструменты, evidence-first отчёты, детерминированные правила и честные ограничения.

Не «ещё один чат с нейросетью», а инженерия вокруг агента: кто принимает решение,
что считается доказательством, что происходит при сбое и где человек обязателен.


## Для кого

- **CTO / техлид:** код, тесты и схема агентного контура.
- **Промышленный заказчик:** кейсы, ограничения, human-gate и отсутствие OT-write.
- **HR:** 4 флагмана, стек и живой сайт без выдуманных метрик.

## Публично / NDA

Публично: 4 sanitized-кейса и bridge. Код Nordicore Agent, клиентские данные, реальные метрики и NDA-детали — private/по запросу. Подробная матрица: [Project Atlas](https://github.com/veless222/project-atlas#публикационная-матрица).

[English one-pager](https://veless222.github.io/en.html)

## Флагманы

### 1. Вибродиагностика — от спектра к проверяемому отчёту
ISO 10816-3, детерминированные правила, evidence на каждый вывод, RAG отдельно от диагноза.
**Case study:** [vibro-diagnostics-case](https://github.com/veless222/vibro-diagnostics-case)

### 2. Grok → DeepSeek: агент через GitHub
Grok имеет только GitHub — мост запускает DeepSeek через Actions:
issue → runner → патч → тесты → PR. Allowlist путей, без доступа к серверу.
**Код:** [grok-deepseek-bridge](https://github.com/veless222/grok-deepseek-bridge)

### 3. Nordekor — Telegram Mini App
Лид-магнит: за 5 вопросов показывает, где ИИ-агент окупится, а где нет.
HTML/CSS/JS + Telegram WebApp.
**Код:** [nordekor-mini-app](https://github.com/veless222/nordekor-mini-app)

### 4. Nordicore Agent — industrial agent platform
Тикеты, смены, job, human-gate, MCP, evidence, learning loop. Код приватный (NDA).
**Case study:** [nordicore-agent-case](https://github.com/veless222/nordicore-agent-case) · demo/архитектурный разбор — по запросу.

## Что умею

- проектировать агентные системы с human-in-the-loop;
- строить MCP/tool-слои и безопасные границы;
- делать детерминированное ядро + LLM только там, где он уместен;
- упаковывать сложное в отчёт, который понимает не только инженер;
- доводить до тестов, CI, Docker и эксплуатации.

## Стек

Python · FastAPI · Pydantic · React/TypeScript · Node · PostgreSQL · Docker · MCP · RAG · GitHub Actions.

## Портфолио

Сайт: [veless222.github.io](https://veless222.github.io/)

## Language Lab

Обучение агента русскому языку без смешивания нормативного и интерпретативного слоёв: SFT/LoRA, IAA, провенанс; «Коловрат» — `modern_myth`, не древний канон. [case](https://github.com/veless222/language-lab-case)

## Мобильные приложения

iOS/Android: Capacitor-пульт, ARKit/LiDAR-сканер, Android-игры и demo-приложения. Каталог: [все проекты](https://veless222.github.io/projects.html#mobile) · [приложения с экранами](https://veless222.github.io/apps.html)

## Все проекты

Карта: [project-atlas](https://github.com/veless222/project-atlas) · [страница проектов](https://veless222.github.io/projects.html)

## Контакты

- Сайт: [nordicore.ru](https://nordicore.ru/)
- Telegram: [@nordekor](https://t.me/nordekor)
