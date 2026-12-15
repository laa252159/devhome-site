# DEVHOME site content

Контент сайта `starkuz.ru` — отдельный проект разработки.

## Что здесь

- `index.html` — страница DEVHOME: шапка с касаткой, заголовок и блок
  «Сервисы» со ссылками на публичные сервисы (Piper TTS, Kokoro TTS, TechTrader,
  skdict, translator);
- `orca.jpg` — фото касатки (NOAA, Public Domain);
- `kustomization.yaml` — собирает ConfigMap `site-content` из двух файлов.

## Как добавить сервис

В `index.html` внутри `.service-grid` скопируйте карточку `<a class="service">`
и поменяйте `href`, название, описание и иконку. Сетка адаптивная: на телефоне
одна колонка, на широком экране — до двух. Внешние ссылки открываются в новой
вкладке.

## Как обновить сайт

```sh
# правите index.html и/или orca.jpg
git add .
git commit -m "описание изменения"
git push
```

Изменения подхватываются автоматически при push в `master`.

Инфраструктура (Ingress, TLS, Deployment, Service) лежит в отдельном приватном
репозитории и здесь не хранится.
