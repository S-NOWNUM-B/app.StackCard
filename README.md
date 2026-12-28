<div align="center">

<img src="apps/web/public/branding/stackcard-v2-app-icon-mono-dark.svg" width="64" height="64" alt="Логотип StackCard">

<h1>StackCard</h1>

<p><b>Конструктор портфолио разработчика в мобильном приложении и браузере</b></p>

<p>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" alt="Dart">
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=000000" alt="Firebase">
</p>

</div>

---

## О проекте

StackCard помогает разработчикам, студентам и начинающим специалистам собрать профиль, навыки, опыт и выбранные проекты в одном портфолио для работодателя или заказчика. GitHub хранит код, а StackCard рассказывает о результате: что сделано, какими технологиями и где это посмотреть. Телефон и браузер работают с одним аккаунтом.

Приложение пока не выпущено в магазинах и не имеет постоянного хостинга: публикация по ссылке, визитка и форма обращения работают только с запущенным сервером. На физическом iPhone сборка не проверялась.

- Профиль, навыки, опыт и образование: все поля необязательные, изменения сохраняются явно
- Библиотека проектов: ручное создание и выборочный импорт публичных репозиториев GitHub
- PDF из сохранённого портфолио с фото, кириллицей и активными ссылками
- Публикация по постоянной ссылке отдельным действием, с обновлением и отзывом; визитка с QR-кодом
- Здоровье портфолио, история версий и подбор под вакансию
- Обращения посетителей с публичной страницы во «Входящих» веб-кабинета
- В мобильном приложении: черновик без сети, режим без аккаунта, тёмная тема и «ДНК стека»

## Архитектура

```mermaid
flowchart LR
    subgraph Client["Клиенты"]
        Mobile["apps/mobile<br/>(Flutter: Android, iOS)"]
        Web["apps/web<br/>(Next.js)"]
        Local[("Hive<br/>локальный черновик")]
    end
    subgraph Server["Сервер (firebase/functions, Node.js)"]
        Api["documentPublication<br/>contactInbox"]
    end
    subgraph Cloud["Firebase"]
        Auth["Auth"]
        DB[("Firestore")]
    end
    subgraph External["Внешние сервисы"]
        GitHub["GitHub REST API"]
    end
    Mobile <--> Local
    Mobile --> Auth
    Web --> Auth
    Mobile <-->|"черновик"| DB
    Web <-->|"черновик, публичная страница"| DB
    Mobile -->|"публикация"| Api
    Web -->|"публикация, обращения"| Api
    Api --> DB
    Mobile --> GitHub
    Web --> GitHub
```

Состояние в мобильном приложении: Provider отвечает за настройки интерфейса, Riverpod — за основную логику. Riverpod даёт внедрение зависимостей без привязки к дереву виджетов и простую подмену репозиториев в тестах, а BLoC добавил бы лишний слой событий. Подробности — в `docs/architecture/architecture.md` и `docs/learning/state-management.md`.

## Запуск

Для веб-версии нужны Node.js 22 и pnpm 12, для мобильной — Flutter 3.47.7. Android требует Android SDK и JDK 21, iOS — macOS и Xcode. Команды выполняются из корня репозитория.

```bash
# установить зависимости веб-приложения
cd apps/web && pnpm install --frozen-lockfile
```

```bash
# создать локальный конфиг, для входа заполнить в нём параметры Firebase
cp apps/web/.env.example apps/web/.env.local
```

```bash
# запустить веб-приложение
cd apps/web && pnpm dev
```

```bash
# получить зависимости мобильного приложения
cd apps/mobile && flutter pub get
```

```bash
# посмотреть идентификаторы подключённых устройств и эмуляторов
flutter devices
```

```bash
# запустить мобильное приложение, подставив идентификатор устройства
cd apps/mobile && flutter run -d "<device-id>"
```

Запуск успешен, когда веб открывается на <http://localhost:3000> (без конфигурации Firebase доступны сайт и примеры), а на устройстве появляется экран входа.
