# Daluobo API: пример подключения на русском

Примеры для Python, Node.js и curl с OpenAI-совместимым API. Daluobo — сторонний сервис, а не официальный баланс OpenAI или DeepSeek. [中文 README](README.md)

- Сайт и регистрация: <https://daluobo.cc.cd>
- Доступные модели и актуальные тарифы: <https://daluobo.cc.cd/pricing>
- Базовый URL API: `https://api.daluobo.cc.cd/v1`

## Быстрый старт

1. Зарегистрируйтесь на сайте и создайте API-ключ в панели управления.
2. Скопируйте `.env.example` в `.env` и задайте `DALUOBO_API_KEY`. Не публикуйте ключ в репозитории.
3. Выберите модель из [актуального списка](https://daluobo.cc.cd/pricing). По умолчанию в примерах используется `deepseek-v4.1-flash`; при необходимости измените `DALUOBO_MODEL`.
4. Запустите пример:

```bash
# Python
pip install -r requirements.txt
python examples/python_chat.py

# Node.js
npm install
npm run chat
```

Или отправьте запрос без SDK:

```bash
curl https://api.daluobo.cc.cd/v1/chat/completions \
  -H "Authorization: Bearer ВАШ_API_КЛЮЧ" \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek-v4.1-flash","messages":[{"role":"user","content":"Привет!"}]}'
```

## Пополнение через код

На сайте откройте окно пополнения, нажмите кнопку покупки кода на 10 USD, затем введите полученный код в поле обмена. [Товар на Plati.Market](https://plati.market/itm/dlb-api-balance-10-usd-instant-redemption-code/6489646).

Для покупателей из России Plati.Market может направить на Plati.me. Доступность **именно этого товара** в Plati.me пока не подтверждена; перед оплатой проверьте доступность и итоговую цену на странице оформления заказа. По сообщению владельца, 7 декабря 2026 года тест в России прошёл успешно: оплата, автоматическая выдача кода и его обмен. Конкретный способ оплаты не записан; статус допуска товара к Plati.me отдельно не подтверждён.

Отдельные модели с пометкой `uncensored` указаны в [списке моделей](https://daluobo.cc.cd/pricing). Это свойство не относится ко всем моделям сервиса.
