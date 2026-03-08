# 🌸 Beauty Radar — Запуск на Netlify

## Структура файлов
```
beauty-netlify/
├── index.html                  ← весь сайт
├── netlify.toml                ← конфиг Netlify
└── netlify/
    └── functions/
        └── chat.js             ← прокси к Anthropic API
```

---

## ШАГ 1 — API ключ Anthropic

1. Зайди на **console.anthropic.com**
2. **API Keys → Create Key**
3. Скопируй ключ `sk-ant-...` (сохрани, больше не покажут!)

---

## ШАГ 2 — Загрузи на Netlify (2 способа)

### Способ А — Drag & Drop (самый простой)
1. Зайди на **app.netlify.com**
2. Перетащи папку `beauty-netlify` прямо на страницу
3. Сайт сразу задеплоится!

### Способ Б — через GitHub
1. Загрузи папку в GitHub репозиторий
2. В Netlify: **Add new site → Import from Git**
3. Выбери репозиторий → Deploy

---

## ШАГ 3 — Добавь API ключ

1. В Netlify открой свой сайт
2. **Site configuration → Environment variables**
3. Нажми **Add a variable**:
   - **Key:** `ANTHROPIC_API_KEY`
   - **Value:** твой ключ `sk-ant-...`
4. Нажми **Save**
5. **Deploys → Trigger deploy → Deploy site**

---

## ШАГ 4 — Готово! 🎉

Сайт доступен по адресу который дал Netlify:
```
https://[random-name].netlify.app
```
Можно подключить свой домен в **Domain settings**.

---

## Цена
- **Netlify:** бесплатно (100GB/месяц)
- **Anthropic API:** ~$0.003 за запрос → 1000 запросов ≈ $3
