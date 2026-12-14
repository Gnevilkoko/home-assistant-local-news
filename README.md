# Local news in Home Assistant (Russia & CIS)

Show the latest news for your city or country on a Home Assistant dashboard, or read it aloud with TTS in the morning.
No custom component needed: it uses the built-in `feedreader` and `rest` integrations.

[Русская версия ниже](#по-русски)

## Option 1: free RSS (no key)

Hourly feeds with the top 30 stories of the last 24 h: Moscow, St. Petersburg, Novosibirsk, Kazan, Yekaterinburg,
Krasnodar and [29 regions](https://gnevilkoko.github.io/cis-news-today/regions.html), plus 15 countries (`kz`, `uz`, `by`, `am`, `ge`, …).

```yaml
# configuration.yaml
feedreader:
  urls:
    - https://gnevilkoko.github.io/cis-news-today/moskva.xml
    - https://gnevilkoko.github.io/cis-news-today/kz.xml
  scan_interval:
    minutes: 30
```

Each new item fires the `feedreader` event. See [`automations.yaml`](automations.yaml) for a Telegram/notify example.

## Option 2: REST sensor with filters (API key)

For keyword, topic or importance filters, use the [Gazetka News API](https://news.scan-dish.tech/en/?utm_source=github&utm_medium=repo&utm_campaign=homeassistant)
(783 sources, 24 h free trial):

```yaml
# configuration.yaml
rest:
  - resource: https://news.scan-dish.tech/api/v1/news?region=RU-MOW&minImportance=3&dedup=true&limit=5
    headers:
      X-Api-Key: !secret gazetka_api_key
    scan_interval: 900
    sensor:
      - name: "Moscow top news"
        value_template: "{{ value_json['items'][0]['headline'] }}"
        json_attributes:
          - items
```

Markdown card:

```yaml
type: markdown
content: >
  {% for a in state_attr('sensor.moscow_top_news', 'items') %}
  - [{{ a.headline }}]({{ a.url }}) · {{ a.source.title }}
  {% endfor %}
```

Morning briefing via TTS: [`automations.yaml`](automations.yaml).

## По-русски

Новости своего города в Home Assistant: карточка на дашборде или утренняя сводка голосом.
Бесплатные RSS-ленты по 29 регионам РФ и 15 странам подключаются через `feedreader` (вариант 1).
Фильтры по теме, ключевым словам и важности доступны через REST-сенсор и [API Газетки](https://news.scan-dish.tech/?utm_source=github&utm_medium=repo&utm_campaign=homeassistant) (вариант 2).
Пробный доступ на 24 часа бесплатно.

License: MIT
