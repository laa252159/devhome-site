# DEVHOME site content

Контент сайта `starkuz.ru` — отдельный проект разработки.

## Что здесь

- `index.html` — главная страница DEVHOME: шапка с касаткой, заголовок и блок
  «Сервисы» (Piper TTS, Kokoro TTS, TechTrader, «Обучение», Counter-Strike 1.6,
  QuakeJS);
- `learning.html` — страница раздела «Обучение» со ссылками на skdict, translator,
  vocabulary и keymemo; в дальнейшем на её базе планируется отдельный сайт по обучению;
- `orca-forge.jpg` — фото касатки;
- `kustomization.yaml` — собирает ConfigMap `site-content` из файлов сайта.

## Как добавить сервис

В нужной странице (`index.html` или `learning.html`) внутри `.service-grid`
скопируйте карточку `<a class="service">` и поменяйте `href`, название, описание
и иконку. Сетка адаптивная: на телефоне одна колонка, на широком экране — до двух.
Внешние ссылки открываются в новой вкладке.

Новый HTML-файл нужно добавить в `kustomization.yaml` и в `items` тома
`site-content` манифеста `test-site.yaml` (приватный репозиторий инфраструктуры),
иначе nginx его не отдаст.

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
