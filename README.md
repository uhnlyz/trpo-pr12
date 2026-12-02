# Практическая работа № 12 - Vue 3 Options API

## Что сделано
Менеджер учебных задач на Vue. Есть 12 записей из dataset, поиск по названию, фильтр, добавление, удаление и смена статуса. Кнопки позволяют проверить состояния loading, error, empty и success из ui_states.json.

## Как запустить
Node.js 20.19+ или 22.12+. Проект собран по структуре шаблона Vite + Vue (файлы подготовлены вручную).
```bash
npm install
npm run dev
```
Открыть http://localhost:5173.

## Файлы
- App.vue - data, computed, methods и mounted.
- FilterPanel.vue - поиск и фильтр.
- ItemList.vue и ItemCard.vue - список и карточка.
- logic.js - загрузка и фильтрация данных.
- public/data/ - исходные JSON.

App хранит состояние, дочерние компоненты получают props и передают события через emit. Список пересчитывается через computed. Изменения не сохраняются после перезагрузки.

## Проверка
```bash
npm test
npm run build
npm run preview
```
Сценарии перечислены в docs/checklist.md. Тесты, сборка и проверка в Chromium прошли на коммите 84e06dc. Результаты можно посмотреть в Actions.
