---
theme: seriph
layout: intro
transition: slide-left # fade-out
background: /assets/intro.jpeg
title: Feature Flags в PHP
titleTemplate: '%s'
author: Sergey Voloshin
info: |
  ## Feature Flags в PHP
  Практический доклад о том, как фиче-флаги решают проблемы разработчиков.
drawings:
  persist: false
mdc: true
colorSchema: light
routerMode: hash
---

---
layout: author
---

# Кто я

- Более 11 лет в веб-разработке
- Работаю тимлидом в Вебпрактик
- Пишу на PHP, Go, Typescript и React
- 5+ лет использую фиче-флаги в проде

---
layout: clients
background: /assets/clients.svg
color: "#5d8392"
---

## Вебпрактик — Digital-интегратор для корпораций

---

# О чем будем говорить

<v-clicks>

- Разберемся, что такое эти ваши фиче-флаги
- Какие проблемы решают
- Какие для этого есть инструменты
- И как правильно с ними работать

</v-clicks>

<LastClickIndicator :at="4" />

---
layout: section
transition: slide-up
---

# Проблемы
с которыми мы сталкиваемся каждый день

---
transition: slide-up
level: 2
---

# Проблема #1: Долгоживущие ветки

<v-clicks>

- Работаем над задачей 2-3 недели в отдельной ветке
- Когда сливаем ветку — ловим конфликты
- Другие команды уже успели изменить тот же код
- Тратим часы на разрешение конфликтов вместо разработки
- Фича может сломаться после слияния, хотя в ветке все работало

</v-clicks>

<LastClickIndicator :at="5" />

---
transition: slide-up
level: 2
---

# Проблема #2: Страх релиза

<v-clicks>

- Накопилось 10-15 задач
- Как обычно, релизим все разом в пятницу вечером
- Что-то ломается, приходится откатывать весь релиз
- А это время, согласования, риски. И потеря всех изменений.

</v-clicks>

<LastClickIndicator :at="4" />

---
transition: slide-up
level: 2
---

# Проблема #3: Тестирование на продакшене

<v-clicks>

- dev не всегда отражает прод
- Хочется "обкатать" функционал на небольшом количестве пользователей
- Нужно собрать отзывы от бета-тестеров

</v-clicks>

<LastClickIndicator :at="3" />

---
transition: slide-up
level: 2
---

# Проблема #4: Зависимость от других команд

<v-clicks>

- Фронтенд закончил задачу, бэкенд еще нет
- Или наоборот — API готово, а фронт в разработке
- Приходится держать код в ветках или делать условия в коде

</v-clicks>

<LastClickIndicator :at="3" />

---
layout: image-right
image: "/assets/this-is.gif"
imageColClass: "w-90 h-50 mt-18 justify-self-center"
---

# Знакомые боли?

- "Не могу слить ветку, много конфликтов"
- "Давайте отложим релиз до понедельника"
- "Что-то сломалось, откатываем всё..."

Думаю, каждый из нас постоянно с этим сталкивается.

<div v-click>

### Все эти проблемы решаемы!

</div>

<LastClickIndicator :at="1" />

---
layout: section
---

# Feature Flags
код есть, но он не выполняется

---

# Что такое Feature Flags?

**Простыми словами:** это выключатели для вашего кода

<div class="grid grid-cols-3">
<!-- Left -->
<div class="col-span-2">

<v-clicks>

**Что они умеют:**

</v-clicks>

<v-clicks>

- Включать/выключать фичи без деплоя
- Тестировать на части пользователей
- Быстро откатывать изменения
- Управлять релизами безопасно

</v-clicks>

<div v-click class="mt-6 text-sm opacity-70">

По сути — это `if-else`, но управляемый извне приложения

</div>

<!-- Left end -->
</div>

<!-- Right -->
<div class="origin-top-right">

<div v-if="$slidev.nav.clicks > 2" class="w-90%">
  <img src="/assets/brain.png" />
</div>

<!-- Right end -->
</div>
</div>

<LastClickIndicator :at="6" />

---
#clicks: 1
---

# Просто выключить?

Мы можем управлять видимостью фичи извне приложения.

Без правки кода, без повторного деплоя.

<div v-if="$slidev.nav.clicks < 2">
<div class="w-70%">
  <img src="/assets/flag-on.png" />
</div>
</div>

<div v-else>
<div class="w-70%">
  <img src="/assets/flag-off.png" />
</div>
</div>

<div class="w-70%">

````md magic-move {lines: true}
```php {*|3-5|5-7}
$features = new FeatureFlags();

if ($features->isEnabled('new_checkout')) {
    // новый checkout
} else {
    // старый checkout
}
```
````

</div>

<LastClickIndicator :at="2" />

---

# Как это работает?

<div v-click>

В самом простом варианте приложение запрашивает флаги у сервиса и, в зависимости от состояния флага,
выполняет или нет определенный код, завернутый в условие.

</div>

<div v-click class="w-100%">
  <img src="/assets/architecture.png" />
</div>

<LastClickIndicator :at="2" />

---
clicks: 7
---

# Рождение и смерть флага

<div class="grid grid-cols-3 gap-2">
<!-- Left -->
<div class="col-span-2">

<div v-click="1">
<div v-if="$slidev.nav.clicks < 7">
<v-clicks>

1. Флаг создан, выключен в production, включен в dev
2. Пишем код, оборачиваем в проверку флага
3. Проверяем на dev, включаем для бета-тестеров
4. Постепенно включаем: 10% → 50% → 100% пользователей
5. Следим за метриками, логами, отзывами
6. Удаляем флаг из кода и старую реализацию

</v-clicks>
</div>

<div v-else="7">

**Самая частая ошибка** — не удалять старые флаги

- Накопление техдолга
- Усложнение кода и тестирования
- Путаница в логике приложения

</div>
</div>

<!-- Left end -->
</div>

<!-- Right -->
<div class="scale-70 origin-top-right">

<div v-if="$slidev.nav.clicks == 1">

```mermaid
graph TD
A[Создание флага]

style A fill:#e1f5ff
```
</div>
<div v-if="$slidev.nav.clicks == 2">

```mermaid
graph TD
A[Создание флага] --> B[Разработка]

style A fill:#e1f5ff
```
</div>
<div v-if="$slidev.nav.clicks == 3">

```mermaid
graph TD
A[Создание флага] --> B[Разработка]
B --> C[Тестирование]

style A fill:#e1f5ff
```
</div>
<div v-if="$slidev.nav.clicks == 4 || $slidev.nav.clicks == 5">

```mermaid
graph TD
A[Создание флага] --> B[Разработка]
B --> C[Тестирование]
C --> D[Rollout]

style A fill:#e1f5ff
```
</div>
<div v-if="$slidev.nav.clicks > 5">

```mermaid
graph TD
A[Создание флага] --> B[Разработка]
B --> C[Тестирование]
C --> D[Rollout]
D --> E[Удаление флага]
E --> F[✅ Завершено]

style A fill:#e1f5ff
style F fill:#e1ffe1
style E fill:#ffe1e1
```
</div>

<!-- Right end -->
</div>
</div>

<LastClickIndicator :at="7" />

---

# Поставка кода != релиз

<div class="grid grid-cols-2 gap-8 mt-8">

<div v-click>

## Поставка кода

- Код попадает на сервер
- Может быть несколько раз в день
- **Код уже на проде, но не виден**

</div>

<div v-click>

## Релиз

- Фича становится доступна пользователям
- Контролируется через feature flags
- **Можно откатить без деплоя**

</div>

</div>

<div v-click class="mt-8 text-center text-xl">

**Feature flags разделяют эти два процесса**

</div>

<LastClickIndicator :at="3" />

---
transition: slide-up
level: 2
---

# И как это решает наши проблемы?

<div v-click>
- <span v-mark.red.line-through="2">Долгоживущие ветки</span> <span v-click="2">Сливаем сразу в master</span>
</div>
<div v-click=3>
- <span v-mark.red.line-through="4">Большой релиз</span> <span v-click="4">Просто включаем флаги по одному</span>
</div>
<div v-click=5>
- <span v-mark.red.line-through="6">Тестирование на продакшене</span> <span v-click="6">Включаем для группы пользователей</span>
</div>
<div v-click=7>
- <span v-mark.red.line-through="8">Невозможно быстро откатить</span> <span v-click="8">Выключили флаг — фича отключена</span>
</div>
<div v-click=9>
- <span v-mark.red.line-through="10">Зависимость команд</span> <span v-click="10">Деплоим с флагом, включем по готовности</span>
</div>

<LastClickIndicator :at="10" />

---
layout: section
---

# TBD
пару слов о <span v-mark.red.circle>Trunk</span>-Based Development

---
transition: slide-up
level: 2
---

# TBD + Feature Flags = ❤️

<div class="grid grid-cols-2 gap-8">
<div v-click>

**Как мы привыкли (Git Flow):**
- Ветки живут неделями
- Сложные конфликты при слиянии
- Остановка разработки перед релизом

</div>
<div v-click>

**Как нужно (TBD):**
- Короткие ветки (1-2 дня)
- Частые отправки кода в master
- Основная ветка всегда стабильна

</div>
</div>

<div v-click class="mt-8 p-4 text-center text-xl">

**Флаги позволяют отправлять незавершенный код в master, не ломая его.**

</div>

<LastClickIndicator :at="3" />

---

# Главный страх TBD

Как я могу коммитить в master, если фича не готова?

<div class="grid grid-cols-2 gap-8 mt-6">
<div>

<div v-click>

### **Без флагов**

</div>

<v-clicks>

1. Копим код в ветке неделю
2. Ветка устаревает
3. Тратим время на разбор конфликтов
4. Страшно катить большой релиз

</v-clicks>

</div>
<div>

<div v-click>

### **С флагами**

</div>

<v-clicks>

1. Не боимся деплоить в master
2. Можно даже несколько раз в день
3. Master всегда рабочий и стабильный
4. Конфликтов меньше из-за частых слияний

</v-clicks>

</div>
</div>

<LastClickIndicator :at="10" />

---

# Как это работает на практике

<div v-click>

Представим, мы разрабатываем новый алгоритм расчета скидок для клиентов.

</div>

<v-clicks>

1.  Создали флаг `new_discount_algorithm` (выключен).
2.  Реализовали новую логику расчета. Обернули в `if` с флагом, отправили в master.
3.  Добавили логирование для сравнения результатов, отправили в master.
4.  Подключили мониторинг и метрики, снова отправили в master.
5.  Включили флаг на **Dev** стенде, отдаем на тестирование.

</v-clicks>

<div v-click class="mt-6 text-center text-xl">

3 деплоя за день (но не релиза!), конфликты минимальны, наша фича полностью скрыта.
</div>

<LastClickIndicator :at="76" />

---
layout: section
---

# Управление флагами
свои конфиги или специализированный сервис

---

# Два подхода к управлению флагами

<v-clicks>

- Первый путь: файлы конфигурации (JSON/YAML)
- Второй путь: специализированные платформы

</v-clicks>

<LastClickIndicator :at="2" />

---

# JSON/YAML файлы

Ручное управление через конфиги

<div class="grid grid-cols-2 gap-8 mt-6">
<div>

<div v-click>

**Плюсы**:
- просто
- бесплатно
- и полный контроль
</div>

</div>
<div>

<div v-click>

**Минусы**:

- нет UI
- нужен деплой для изменений
- нет аналитики
</div>

</div>
</div>

---
layout: two-cols
transition: fade
---

# Простой пример

<div v-click>

### Создаем json файл

```json
{
  "dev": {
    "new_checkout": true,
    "promo_banner": false,
    "redis_cache": true
  },
  "production": {
    "new_checkout": false,
    "promo_banner": false,
    "redis_cache": true
  }
}
```

</div>

---
layout: two-cols
---

# Простой пример


<h3 v-if="$slidev.nav.clicks < 1">Создаем класс проверки флагов</h3>
<h3 v-else>Проверяем</h3>


````md magic-move {lines: true}
```php
class FeatureFlags
{
    private array $flags;

    public function __construct()
    {
        $this->flags = json_decode(
            file_get_contents('features.json'), true
        );
    }

    public function isEnabled(string $flag): bool
    {
        return $this->flags[$flag] ?? false;
    }
}

```

```php
// Использование
$features = new FeatureFlags();

if ($features->isEnabled('new_checkout')) {
    // новый checkout
}

```
````

---
layout: cover
background: /assets/unleash-screenshot.svg
---

# Знакомимся с Unleash

---

# Open-source платформа для feature flags

<v-clicks>

- Одна из самых популярных open-source платформ
- Активное комьюнити
- Можем развернуть у себя бесплатно
- Можно использовать встроенный Unleash в Gitlab

</v-clicks>

<LastClickIndicator :at="4" />

---

# Что есть в бесплатной версии

### Основные возможности Unleash (Open Source)

<v-clicks>

- Различные стратегии отображения флагов
- 2 окружения из коробки (development + production)
- API и SDKs для PHP, Node, Java и др.
- Метрики и логи

</v-clicks>

<LastClickIndicator :at="4" />

---

# Чего нет в бесплатной версии

### Ограничения Open Source версии

<v-clicks>

- Только 2 окружения dev + prod
- Только 1 проект
- До 5000 активных фиче-флагов
- 30 стратегий на флаг в каждой среде
- Нет SSO
- Базовый RBAC

</v-clicks>

<LastClickIndicator :at="6" />

---
transition: fade
---

# Подключаем Unleash к проекту

<div v-click>

Ставим через composer:
```bash
composer require unleash/client
```

</div>

<div v-click>

Вам также понадобится реализация PSR-18 и PSR-17. <br>
Например, Guzzle и Symfony Cache:

```bash
composer require guzzlehttp/guzzle symfony/cache
```

</div>

<LastClickIndicator :at="2" />

---

# Подключаем Unleash к проекту

<div></div>

Запрашиваем объект с флагами и проверяем:
```php
<?php

use Unleash\Client\UnleashBuilder;

$unleash = UnleashBuilder::create()
    ->withAppName('My app')
    ->withAppUrl('https://app-unleash.com')
    ->withInstanceId('My-Instance')
    ->build();

if ($unleash->isEnabled('my-feature-flag')) {
    // do something
}
```

---

# Как это работает внутри

<v-clicks>

- SDK запрашивает конфигурацию флагов
- Флаги кешируются локально
- Периодически кеш обновляется
- Если сервер недоступен, используется старый кеш

</v-clicks>

<LastClickIndicator :at="4" />

---
layout: image-right
image: "/assets/gradual-rollout.png"
imageColClass: "w-68 justify-self-end"
---

# Стратегии в Unleash

Unleash позволяет гибко управлять тем, для кого включен флаг

<div v-click class="mb-4">

### Основные стратегии

</div>

<v-clicks>

- **Gradual Rollout**: позволяет включить фичу на определенный процент пользователей. Самая популярная стратегия, обычно ее достаточно для большинства случаев.
- **Standard**: флаг включен для всех (или выключен для всех)
- **IPs**: включение для конкретных IP-адресов из списка
- **Hosts**: включение для конкретных серверов

</v-clicks>

<div v-click>

Можно комбинировать несколько стратегий для одного флага

</div>

<LastClickIndicator :at="6" />

---
layout: cover
background: /assets/gitlab.png
---

# Пару слов о Gitlab

---

# Встроенный Unleash в GitLab

В GitLab есть встроенный Unleash, который покрывает основной функционал feature flags

<div v-click>

**Но есть ограничения:**

</div>

<v-clicks>

- Нет аналитики и метрик использования флагов
- Нельзя создавать кастомные стратегии
- Ограниченный UI по сравнению с полноценным Unleash

</v-clicks>

<LastClickIndicator :at="4" />

---
layout: cover
background: /assets/growthbook-screenshot.png
---

# Знакомимся с GrowthBook

---

# Open-source платформа с фокусом на эксперименты

<v-clicks>

- Относительно новая платформа (2021)
- Акцент на A/B тесты и эксперименты
- Тоже open-source

</v-clicks>

<LastClickIndicator :at="3" />

---

# Что умеет GrowthBook

### Основные возможности GrowthBook

<v-clicks>

- Feature flags + A/B тестирование из коробки
- Статистический анализ экспериментов (расчёты конверсий, графики)
- Интеграция с аналитикой (например, Google Analytics)
- Не лимитированные пользователи, проекты и окружения
- Но работает на Python 🤔

</v-clicks>

<LastClickIndicator :at="5" />

---
transition: fade
---

# Подключаем GrowthBook

Ставим через composer:
```bash
composer require growthbook/growthbook
```

---

# Подключаем GrowthBook

Запрашиваем объект с флагами и проверяем:
```php
<?php

use Growthbook\Growthbook;

$growthbook = Growthbook::create();
$growthbook->initialize("sdk-token", "https://app-growthbook.com");

if ($growthbook->isOn('my-feature-flag')) {
    // do something
}
```

---

# Сравнение: Unleash vs GrowthBook

<div v-click>

## Основные различия

</div>

<v-clicks>

- Unleash: больше про управление релизами
- GrowthBook: больше про эксперименты
- Оба open-source, оба подходят для PHP
- Unleash более зрелый и стабильный
- GrowthBook более гибкий для A/B тестов

</v-clicks>

<br/>

<div v-click>

## Когда что выбрать

</div>

<v-clicks>

**Unleash** → Фокус на контролируемом релизе и быстром откате

**GrowthBook** → Фокус на A/B тестах и аналитике

</v-clicks>

<LastClickIndicator :at="9" />

---
layout: section
---

# Если Unleash упадет
отключится половина сайта?

---

# Долгосрочное кеширование флагов

<v-clicks>

- Проблема: сервер флагов упал надолго, кеш устарел
- SDK вернет устаревшее значение (или вообще не вернет)
- Решение: fallback cache в файле (или БД)

</v-clicks>

<LastClickIndicator :at="3" />

---

# Как я это сделал

- При успешном обновлении — сохраняем в файл
- При ошибке подключения — загружаем из файла

````md magic-move {lines: true}
```php {*|13|7|*}
/**
 * Получение флагов
 */
public function setFlags(): void
{
    $this->flags = UnleashBuilder::createForGitlab()
        ->withBootstrapFile($this->getFallbackCache())
        ->withGitlabEnvironment(env('APP_ENV', 'prod'))
        ->withAppUrl('https://gitlab.com/api/v4/feature_flags/unleash/000000')
        ->withCacheTimeToLive(60)
        ->build();

    $this->setFallbackCache();
}
```

````

---
clicks: 4
---

# Как это решил Unleash

<div v-click>

Unleash разработал кеширующий прокси сервер (Unleash Edge), который располагается между вашим приложением и сервером Unleash.

</div>

<div v-click>

Сервер написан на Go и способен обрабатывать тысячи запросов, а также способен масштабироваться вертикально.

</div>

<div v-click>

Помимо прямого подключения Edge к экземпляру Unleash, также возможно подключиться к другому экземпляру Edge

</div>

<div v-if="$slidev.nav.clicks == 3" class="scale-70">
```mermaid
graph LR
  A(Client) -->|Fetch toggles| B((Edge))
  B-->|Fetch toggles| C((Unleash))
```
</div>

<div v-if="$slidev.nav.clicks == 4" class="scale-70">
```mermaid
graph LR
  A(Client 1) -->|Fetch toggles| C((Edge 1))
  B(Client 2) -->|Fetch toggles| D((Edge 2))
  C-->|Fetch toggles| E((Edge 3))
  D-->|Fetch toggles| E
  E-->|Fetch toggles| F((Unleash))
```
</div>

<LastClickIndicator :at="4" />

---

# Что стоит запомнить

<v-clicks>

- Не делайте зависимости между флагами
- Документируйте флаги
- Мониторьте использование
- Удаляйте старый код после удаления флага

</v-clicks>

<LastClickIndicator :at="4" />

---
layout: section
---

# Проблемные кейсы
когда флаги работают не так, как ожидается

---
transition: fade
---

# Мобильные приложения

### **Флаги становятся долгоживущими**

<v-clicks>

- Пользователи не обновляют приложения месяцами
- Размещение в App Store и Google Play занимает время
- Невозможно "выключить" старую версию приложения
- Флаг должен жить, пока хотя бы 1% пользователей на старой версии

</v-clicks>

<div v-click class="mt-6 p-4">

В мобильной разработке флаги живут не недели, а месяцы, а иногда и годы

</div>

<LastClickIndicator :at="5" />

---

# Мобильные приложения

### **Как с этим работать**

<v-clicks>

- Планируйте флаги на долгий срок
- Используйте версионирование в запросах к API
- Серверные флаги для отключения фичи при критических багах
- Мониторьте версии приложений у пользователей

</v-clicks>

<LastClickIndicator :at="4" />

---

# API и флаги

<div v-click class="mb-6">

### **Антипаттерн!**

</div>

<v-clicks>

- API — это контракт между клиентом и сервером
- Флаги сделают поведение непредсказуемым, <span v-mark.red="3">нельзя изменять контракт по флагу</span>
- Флаги **нужно** использовать только во внутренней логике
- Важно понимать, **где** и **как** применять

</v-clicks>

<LastClickIndicator :at="5" />

---

# Стабильный контракт

<div class="grid grid-cols-2 gap-8 mt-6">

<div v-click="1">

**Непредсказуемый контракт**


````md magic-move {at:2, lines: true}
```php {*|4-5,11|*}
if ($flags->isEnabled('new_user_format')) {
    return [
        'id' => $user->id,
        'name' => $user->fullName,
        'email' => $user->email
    ];
}

return [
    'id' => $user->id,
    'username' => $user->name
];
```
````

</div>
<div v-click="4">

**Версионирование предпочтительнее**

````md magic-move {at:5, lines: true}
```php {*|1,7|*}
// /api/v1/users
return [
    'id' => $user->id,
    'username' => $user->name
];

// /api/v2/users
return [
    'id' => $user->id,
    'name' => $user->fullName,
    'email' => $user->email
];
```
````

</div>

</div>

<LastClickIndicator :at="6" />

---

# Когда флаги в API работают отлично

<h3 v-if="$slidev.nav.clicks < 4">Внутренняя логика</h3>
<h3 v-else>Персонализированные флаги</h3>

````md magic-move {lines: true}
```php {*|5,6|7,8|*}
public function getProduct(Request $request): Products
{
  $query = $request->getParams();

  if ($this->flags->isEnabled('use_elasticsearch')) {
      $products = $this->elasticSearch->search($query);
  } else {
      $products = $this->database->search($query);
  }

  return $products;
}
```

```php {*|3,5|3,5-7|*}
public function getProducts(Request $request): Products
{
  $user = $request->user();

  if ($this->flags->isEnabledForUser('new_recommendations', $user)) {
      return $this->newRecommendationEngine->get($user);
  }

  return $this->recommendationEngine->get($user);
}
```
````

<v-clicks class="mt-6">

- Изменение внутренней реализации без изменения API контракта
- Персонализация на уровне пользователей
- A/B тестирование новой логики на части аудитории

</v-clicks>

<LastClickIndicator :at="10" />

---

# Миграции и модели данных

### **Флаги не работают с изменениями БД**

<v-clicks>

- Миграция выполняется один раз
- Невозможно "откатить" структуру через флаг
- Код должен работать и со старой, и с новой схемой
- **Нужна обратная совместимость даже без флагов**

</v-clicks>

<LastClickIndicator :at="4" />

---

# Цена фиче‑флагов для кода

<v-clicks>

- Флаги добавляют ветвление — каждый флаг это дополнительный if-else в коде
- Становится сложнее тестировать (нужно тестировать оба пути)
- И чем больше флагов, тем сложнее

</v-clicks>

<div v-click class="mt-6">
Это не повод не использовать флаги, но нужно понимать, что они усложняют код.
</div>

<LastClickIndicator :at="4" />

---

# Флаги — не серебряная пуля

### Когда НЕ использовать флаги

<v-clicks>

- Не для каждого if-else нужен флаг
- Не используйте для конфигурации, для этого есть env-переменные
- Не управляйте бизнес-логикой (флаг не заменяет бизнес‑правила, это ответственность кода)
- <span v-mark.red="5">Используйте для управления релизами и экспериментов</span>

</v-clicks>

<LastClickIndicator :at="5" />

---

# Что мы узнали

<v-clicks>

- Feature flags решают реальные проблемы разработчиков
- Позволяют полноценно работать с TBD
- Unleash — надежное решение для управления релизами
- GrowthBook — отличный вариант для A/B экспериментов
- Gitlab — если есть свой self-hosted (и он не закрыт WAF)
- Главное — не забывать удалять флаги

</v-clicks>

<LastClickIndicator :at="6" />

---
layout: default
class: text-left
---

# Где узнать больше

Полезные ресурсы:

- Документация Unleash: https://docs.getunleash.io
- Документация GrowthBook: https://docs.growthbook.io

<div class="mt-6">

Мой опыт — готов поделиться

</div>

---
layout: center
class: text-center
---

# Спасибо за внимание!

Вопросы?
