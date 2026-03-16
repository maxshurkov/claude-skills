# Claude Skills — Краткое руководство

Минималистичный справочник по созданию Skills для Claude. Только самое нужное: структура, правила, паттерны.

🔗 **[Открыть страницу](https://maxshurkov.github.io/claude-skills)**

---

## Что внутри

- Что такое Skill и как устроен Progressive Disclosure
- Структура файлов и железные правила
- YAML frontmatter: обязательные и опциональные поля
- Как писать description (формула + примеры)
- Три типа skills с примерами
- Паттерны для MCP-интеграций
- Типичные проблемы и решения
- Чеклист перед публикацией

## Быстрый старт

```yaml
---
name: your-skill-name
description: Что делает. Подключать когда пользователь просит [конкретные фразы].
---

# Ваш Skill

## Инструкции
...
```

Три правила имени skill:
- Файл называется ровно `SKILL.md` (регистр важен)
- Папка в kebab-case: `my-skill`, не `My Skill`
- Нет XML-тегов `< >` во frontmatter

## Структура

```
your-skill-name/
├── SKILL.md          ← обязательный
├── scripts/          ← опционально
├── references/       ← опционально
└── assets/           ← опционально
```

## Ресурсы

- [Документация Anthropic](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills)
- [Примеры Skills](https://github.com/anthropics/skills)
- [Открытый стандарт AgentSkills](https://agentskills.io/home)
- [Полный перевод руководства](https://fkonovalov.github.io/claude-skills-guide-ru/)
- [Оригинал PDF (EN)](https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf)

---

Основано на официальном руководстве Anthropic «The Complete Guide to Building Skills for Claude».
