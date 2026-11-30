# Design System: СОЛЮШИН (Solution Club)
> **Project ID:** 249835495669685469
> **Single Source of Truth** (Code + Google Stitch + 3D Blender)
> **Stack:** HTML5 + Tailwind CSS (JIT) + Vanilla JS | **Variance:** 7/10 | **Density:** 4/10 | **Motion:** 5/10

---

## 1. Visual Theme & Atmosphere (Stitch & Art Direction)
- **Aesthetic Style:** Clean Editorial Minimalist & Tactile Service Luxury (Bento Grid + Editorial Modernism).
- **Atmosphere & Mood:** Deep obsidian and slate ink contrast with vivid signal solar yellow accents (`#FCEA0E`), resting on warm-mineral chalk surfaces (`#F8FAFC`). Generous whitespace, tactile cards with whisper-soft shadows, and crystal-clear typographic hierarchy evoke effortless calm, surgical cleanliness, and high-ticket hotel hospitality.
- **Signature Element:** Dual Dynamic Brand Identity with seamless mode switching:
  - **«Чистота» (Cleaning Mode):** Signature Solar Brand Yellow (`#FCEA0E`) with dark obsidian ink (`#0F172A` / `#222222`), warm amber badges (`#FEF3C7` / `#D97706`), and espresso trust-section (`#2A1B14`).
  - **«Ремонт» (Building Mode):** Architectural Crimson (`#E30613`) / Warm Terracotta (`#E09F3E`), deep stone darks (`#1C1917` / `#1B2A4A`), and neutral surfaces (`#FAF8F5` / `#F3EFEA`).
  - **Interactive Cleaning Constructor:** Real-time multi-room and meterage pricing engine with dynamic parameter-encoded Telegram checkout.

---

## 2. Color Palette & CSS Tokens (Code & Stitch)

### 2.1. Core Palette: Mode «Чистота» (Cleaning, Default)

| Role | Descriptive Name (for Stitch) | Hex | CSS Variable | Functional Usage |
|------|-------------------------------|-----|--------------|------------------|
| Primary Brand / Ink | Deep Slate Obsidian | `#0F172A` | `--color-primary-dark` | Главные заголовки, тёмные подложки, карточки навигации |
| Primary Accent / CTA | Solar Brand Yellow | `#FCEA0E` | `--primary-color` | Главные кнопки CTA, онлайн-запись, акцентные рамки |
| CTA Hover (Yellow) | Rich Amber Gold Hover | `#E5D400` | `--color-accent-hover` | Состояние hover для основных жёлтых кнопок CTA |
| CTA Hover Variant 1 | Solar Gold Hover 1 | `#EBD908` | `--color-accent-hover-1` | Состояние наведения в кнопках доверия и виджетах |
| CTA Hover Variant 2 | Solar Gold Hover 2 | `#EBD90A` | `--color-accent-hover-2` | Альтернативное состояние hover для кнопок форм |
| CTA Hover Variant 3 | Solar Gold Hover 3 | `#EBDA0A` | `--color-accent-hover-3` | Состояние hover в кнопках Cookie-баннера |
| CTA Hover Variant 4 | Solar Gold Hover 4 | `#ECD908` | `--color-accent-hover-4` | Плавный переход активных переключателей |
| On Accent / Ink | Deep Charcoal Ink | `#222222` | `--text-on-primary` | Высококонтрастный текст поверх жёлтых кнопок CTA |
| Dark Button Text | Midnight Gray Ink | `#111827` | `--color-on-accent` | Контрастный тёмный текст на акцентных кнопках (Gray 900) |
| Surface Background | Warm Mineral White | `#F8FAFC` | `--color-background` | Основной холст страницы (Slate 50) |
| Surface Card | Elevated Pure White | `#FFFFFF` | `--color-card` | Карточки тарифов, калькулятора, модальные окна |
| Surface Subtle | Soft Ice Slate | `#F1F5F9` | `--color-muted` | Вторичные кнопки, переключатели метража (Slate 100) |
| Surface Elevated Dark | Deep Slate Card Dark | `#1E293B` | `--color-card-dark` | Карточки в тёмном режиме, бейджи калькулятора (Slate 800) |
| Border Default | Hairline Slate Border | `#E2E8F0` | `--color-border` | Основные разделители и рамки карточек (Slate 200) |
| Border Subtle | Subtle Slate Divider | `#CBD5E1` | `--color-border-subtle` | Скроллбары, трек инпутов, деликатные линии (Slate 300) |
| Text Primary | Deep Slate Charcoal | `#0F172A` | `--color-foreground` | Заголовки разделов, названия тарифов, важные цифры |
| Text Body | Charcoal Slate Body | `#334155` | `--color-text-body` | Наборный текст, пункты чек-листов (Slate 700) |
| Text Secondary | Slate Medium Text | `#475569` | `--color-secondary` | Описания тарифов, параграфы оферты (Slate 600) |
| Text Muted | Weathered Slate Caption | `#64748B` | `--color-muted-foreground` | Подписи, микротекст, вторичные метки (Slate 500) |
| Text Subtle / Hint | Light Slate Hint | `#94A3B8` | `--color-text-hint` | Подсказки калькулятора, единицы измерения (Slate 400) |

### 2.2. Warm Badges, Trust Surfaces, Semantic Badges & Social Proof

| Role | Descriptive Name (for Stitch) | Hex | CSS Variable | Functional Usage |
|------|-------------------------------|-----|--------------|------------------|
| Badge Highlight Warm | Honey Amber Accent | `#D97706` | `--color-amber-accent` | Иконка подарка «1 час глажки», броские бейджи (Amber 600) |
| Badge Warm Dark | Deep Chestnut Amber | `#B45309` | `--color-amber-dark` | Тёмный акцент плашек (Amber 700) |
| Warm Gold Star | Vivid Amber Star | `#F59E0B` | `--color-star-rating` | Звёзды рейтинга 5.0 на Яндекс Картах (Amber 500) |
| Warm Amber Glow | Light Golden Amber | `#FBBF24` | `--color-star-glow` | Дополнительный тёплый оттенок звёзд и куки (Amber 400) |
| Warm Eyebrow / Review | Cognac Amber Text | `#92400E` | `--color-amber-800` | Текст брови калькулятора и аватар отзыва Искра-Парк (Amber 800) |
| Warm Badge Text | Dark Amber Text | `#78350F` | `--color-badge-text-warm` | Текст на бейдже «1 час глажки в подарок» (Amber 900) |
| Warm Badge Surface | Pale Honey Cream | `#FEF3C7` | `--color-badge-bg-warm` | Подложка бейджа «1 час глажки в подарок» (Amber 100) |
| Warm Surface Tint | Amber Light Tint | `#FFFBEB` | `--color-amber-tint` | Деликатный тёплый фон сервисных уведомлений (Amber 50) |
| Semantic Before (Red) | Crimson Alert Pill | `#DC2626` | `--color-badge-before` | Бейдж «ДО» в галерее результатов уборок (Red 600) |
| Semantic After (Green) | Emerald Clean Pill | `#059669` | `--color-badge-after` | Бейдж «ПОСЛЕ» в галерее результатов уборок (Emerald 600) |
| Semantic Success Icon | Vivid Emerald Check | `#10B981` | `--color-success-icon` | Иконка «Твёрдая смета в договоре» (Emerald 500) |
| Semantic Success Surface | Mint Ice Background | `#ECFDF5` | `--color-success-surface` | Подложка плашки «Твёрдая смета в договоре» (Emerald 50) |
| Semantic Success Border | Pale Mint Border | `#A7F3D0` | `--color-success-border` | Граница плашки гарантии сметы (Emerald 200) |
| Semantic Success Deep | Forest Emerald Avatar | `#065F46` | `--color-emerald-800` | Текст аватара отзыва Family Club (Emerald 800) |
| Semantic Success Light | Fresh Mint Pill | `#D1FAE5` | `--color-emerald-100` | Фон аватара отзыва Family Club (Emerald 100) |
| Semantic Success Text | Deep Forest Text | `#064E3B` | `--color-success-text` | Текст плашки «Твёрдая смета в договоре» (Emerald 900) |
| Social Proof Blue Text | Indigo Royal Text | `#1E40AF` | `--color-blue-800` | Текст аватара отзыва Сердце Столицы (Blue 800) |
| Social Proof Blue Surface | Soft Cloud Blue | `#DBEAFE` | `--color-blue-100` | Фон аватара отзыва Сердце Столицы (Blue 100) |
| Trust Dark Surface 1 | Warm Espresso Trust | `#2A1B14` | `--color-trust-bg-cleaning` | Фоновая подложка блока доверия в режиме «Чистота» |
| Trust Dark Surface 2 | Dark Roast Walnut | `#261C14` | `--color-dark-surface-2` | Градиентный переход подложки контактов и футера |
| Trust Dark Surface 3 | Night Espresso Base | `#1C140E` | `--color-dark-surface-3` | Тёмная основа контактной секции |
| Trust Dark Surface 4 | Deep Obsidian Coffee | `#140E0A` | `--color-dark-surface-4` | Глубокий теневой градиент футера |
| Midnight Accent Navy | Architectural Navy Deep | `#1B2A4A` | `--color-navy-deep` | Фоновая подложка блока доверия в режиме «Ремонт» |
| Midnight Slate Overlay | Deep Void Slate | `#121824` | `--color-void-slate` | Полупрозрачные наложения подложки Hero |
| Obsidian Dark Core | Pure Obsidian Dark | `#181818` | `--color-obsidian-dark` | Тёмные элементы управления |

### 2.3. Theme Mode «Ремонт» (Turnkey Repair & Construction)

| Role | Descriptive Name (for Stitch) | Hex | CSS Variable | Functional Usage |
|------|-------------------------------|-----|--------------|------------------|
| Building Primary (Red) | Architectural Crimson Red | `#E30613` | `--primary-building` | Главный акцент ремонта, красное окно в логотипе, CTA |
| Building Red Hover | Deep Crimson Hover | `#C20510` | `--color-building-hover` | Состояние hover кнопки CTA в режиме ремонта |
| Building Terracotta | Warm Amber Terracotta | `#E09F3E` | `--color-terracotta` | Архитектурный тёплый акцент для сметы ремонта |
| Building Dark Surface | Deep Stone Charcoal | `#1C1917` | `--color-stone-dark` | Тёмные панели и карточки раздела ремонта (Stone 900) |
| Building Background | Warm Linen Chalk | `#FAF8F5` | `--color-building-bg` | Фоновое полотно раздела ремонтно-отделочных работ |
| Building Card Surface | Muted Parchment Surface | `#F3EFEA` | `--color-building-card` | Поверхности карточек пакетов ремонта |

---

## 3. Typography Rules
- **Primary Body & Heading Font:** `'Inter'` (веса `400`, `500`, `600`, `700`, `800`, `900`). Чистый геометрический неогротеск европейского класса, оптимизированный под экраны мобильных устройств и десктопов.
  - Плотный премиальный трекинг для заголовков: `tracking-tight` (-0.025em) и `tracking-tighter` (-0.04em).
  - Оптимизация переносов заголовков: `text-wrap: balance` для защиты от висячих предлогов.
  - Высота строки наборного текста: `leading-relaxed` (1.625).
- **Icon Font:** `'Material Symbols Outlined'` (веса 100..700, заливка FILL 0..1). Иконографическая система Google для сервисных чек-листов, рейтингов, бейджей и навигации.
- **Monospace Font:** `'Inter'` / `'Geist Mono'` с активацией CSS-свойства `font-variant-numeric: tabular-nums` (предотвращает прыжки цифр в калькуляторе при пересчёте).
- **Google Fonts CSS Import:**
```css
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@20..48,100..700,0..1,-50..200&display=swap');
```

### 3.1. Typographic Hierarchy Scale

| Level | Size | Weight | Line Height | Tracking | Application |
|---|---|---|---|---|---|
| **Display Hero** | `48px–64px` (`text-4xl lg:text-6xl`) | 900 (`font-black`) | `1.05` | `-0.03em` | Главный оффер в первом экране Hero |
| **Heading 1** | `36px–44px` (`text-3xl lg:text-4xl`) | 800 (`font-extrabold`) | `1.15` | `-0.02em` | Заголовки основных секций («Безупречный порядок») |
| **Heading 2** | `24px–28px` (`text-2xl lg:text-3xl`) | 700 (`font-bold`) | `1.25` | `-0.015em` | Названия карточек тарифов, заголовок калькулятора |
| **Heading 3** | `18px–20px` (`text-lg lg:text-xl`) | 700 (`font-bold`) | `1.35` | `normal` | Подзаголовки блоков, модальные заголовки |
| **Body Large** | `16px–18px` (`text-base lg:text-lg`) | 400 / 500 | `1.6` | `normal` | Вводные лид-абзацы секций |
| **Body Regular** | `14px–15px` (`text-sm`) | 400 / 500 | `1.5` | `normal` | Пункты чек-листов, описания работ, отзывы |
| **Caption / Legal** | `11px–12px` (`text-xs`) | 500 / 600 | `1.4` | `+0.01em` | Юридические дисклеймеры, копирайты, сноски |

---

## 4. Component Stylings & Physical Geometry (for Stitch & CSS)

### 4.1. Buttons & Interactive Controls
- **Primary CTA Button:** Капсульная форма (`rounded-full`), фирменная солнечная заливка `#FCEA0E`, высококонтрастный тёмный текст `#0F172A` / `#222222` с начертанием `font-bold` или `font-black`. Эффект приподнятости `shadow-lg shadow-[#FCEA0E]/20`, тактильный отклик при клике `:active` (`scale-[0.98]`).
- **Hero Secondary Button:** Стеклянная полупрозрачная капсула (`bg-white/10 backdrop-blur-md border border-white/20 rounded-full text-white`), плавное осветление фона при наведении.
- **Service Toggle Switch (Чистота / Ремонт):** Капсульный контейнер с размытием фона `bg-white/10 backdrop-blur-md border border-white/15 rounded-full p-1.5`. Активная кнопка подсвечена заливкой `#FCEA0E` (в режиме клининга) или `#E30613` (в режиме ремонта), неактивная — мягкий полупрозрачный белый `text-white/70 hover:text-white`.
- **Counter Controls (+ / -):** Скругленные квадраты (`rounded-xl` / `w-10 h-10`), мягкий серый фон `bg-slate-100 hover:bg-slate-200 text-slate-700`, предотвращение выделения текста `select-none`.
- **Pulsing YClients Widget Button:** Плавающий круглый виджет `.yButton` в правом нижнем углу экрана (`rounded-full`, bg `#FCEA0E`, цвет текста `#222222 !important`, пульсирующие волны `.yButtonWave` с `border-color: #FCEA0E !important`).

### 4.2. Cards & Containers
- **Tariff & Calculator Cards:** Монументальные скругления `rounded-3xl` (`24px–32px`), чистый белый фон `#FFFFFF`, деликатная граница `1px solid #E2E8F0`, парящая рассеянная тень `.whisper-shadow` (`0 10px 30px -10px rgba(0, 0, 0, 0.08)`).
- **Featured Card («Популярное — Генеральная уборка»):** Выделена золотой рамкой `border-2 border-[#FCEA0E]`, позиционированный верхний бейдж «Хит выбор клиентов», увеличенная тень при наведении.
- **Room Selector Pills in Mobile Calculator:** Три полноразмерные карточки во всю ширину экрана на смартфонах с выравниванием цены справа, широкие сбалансированные колонки на десктопе (`rounded-2xl`, активное состояние `bg-slate-900 text-white`).

### 4.3. Badges, Chips & Semantic Tags
- **Бейдж «ДО» (Галерея результатов):** Компактная таблетка `rounded-lg px-3 py-1 bg-[#DC2626] text-white font-black text-xs uppercase tracking-wider`.
- **Бейдж «ПОСЛЕ» (Галерея результатов):** Компактная таблетка `rounded-lg px-3 py-1 bg-[#059669] text-white font-black text-xs uppercase tracking-wider`.
- **Плашка подарка «1 час глажки белья в подарок»:** Тёплая янтарная подложка `bg-[#FEF3C7] border border-[#FDE68A] text-[#78350F] rounded-2xl p-3.5 flex items-center gap-3` с иконкой `redeem` цвета `#D97706`.
- **Плашка «Твёрдая смета в договоре»:** Ментоловая подложка `bg-[#ECFDF5] border border-[#A7F3D0] text-[#064E3B] rounded-2xl p-3.5 flex items-center gap-3` с иконкой `verified_user` цвета `#059669`.

### 4.4. Dialogs & Cookie Banner
- **Native `<dialog>` Modals:** Скругление `rounded-3xl`, максимальная ширина `max-w-2xl w-[92%]`, тёмный размытый бэкдроп `dialog::backdrop { background: rgba(0, 0, 0, 0.65); backdrop-filter: blur(4px); }`, кастомный стилизованный скроллбар `.modal-scroll`.
- **Floating Cookie Banner:** Плавающий плагин `#cookie-banner` (`fixed bottom-4 left-4 right-4 md:left-8 md:max-w-md z-50 rounded-2xl p-4 bg-slate-900/95 backdrop-blur-md border border-white/15 text-white`).

---

## 5. Layout, Spacing & Section Architecture

### 5.1. Page Pattern Architecture
- **Section 0: Header & Navigation:** Статусный логотип «СОЛЮШИН» (кириллица, векторная крыша и окна), телефон `+7 (929) 572-08-14`, быстрая онлайн-запись (`ms_booking`) и переход в Telegram.
- **Section 1: Hero Stage (Split-screen toggle):** Динамический заголовок с переключателем «Чистота» / «Ремонт», якорная кнопка расчета сметы и Telegram.
- **Section 2: Tariffs Bento Catalog (`#cleaning-services`):** 3 структурированные карточки («Поддерживающая», «Генеральная», «После ремонта») с раскрывающимися аккордеонами чек-листов.
- **Section 3: Extra Services:** Карточки мытья окон (1 000 ₽/створка), глажки белья (1 000 ₽/час) и партнерской химчистки мягкой мебели.
- **Section 4: Interactive Cleaning Constructor (`#calculator`):** Выбор базы, метража, слайдер, счетчики створок и часов, чекбоксы бытовой техники с живым расчетом сметы.
- **Section 5: Before / After Gallery:** 4 наглядные карточки сравнения фактов очистки сложных поверхностей.
- **Social Proof & Reviews:** Верифицированный рейтинг 4,5 и дословные отзывы реальных клиентов с Яндекс Карт филиала в БЦ «Искра-Парк» (`ID 131150247492`), блок сравнения подходов (NMT Consideration Set) и аккордеон частых вопросов (FAQ).
- **Section 7: Trust & Guarantees:** 100% материальная ответственность, окно 3 часа на замечания, кнопка договора оферты.
- **Section 8: Location & Contacts:** Интерактивный Iframe Яндекс Карт (БЦ «Искра-Парк», Ленинградский пр-т, 35), прямой телефон и реквизиты ООО «Солюшин».
- **Section 9: Legal Footer:** Копирайт, ОГРН, ИНН, ссылки на Оферту, Политику ПДн и Согласие.

### 5.2. Spacing Scale & CSS Tokens

Для обеспечения прецизионной геометрической сетки и предотвращения расхождений при аудите зафиксирована полная шкала отступов:

- `--space-2xs`: `2px`
- `--space-xs`: `4px`
- `--space-sm-alt`: `6px`
- `--space-sm`: `8px`
- `--space-md-sm`: `10px`
- `--space-md-alt`: `14px`
- `--space-md`: `16px`
- `--space-lg`: `24px`
- `--space-xl`: `32px`
- `--space-2xl`: `48px`
- `--space-3xl`: `64px`

### 5.3. Viewport & Responsiveness
- Контейнер сетки: `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8` (с сужением до `max-w-5xl` в Hero и `max-w-4xl` в калькуляторе).
- Viewport Budget: `min-h-[100dvh]` вместо устаревшего `100vh` для идеальной высоты без скачков адресной строки в мобильном браузере.
- Mobile First: адаптация под смартфоны `360px–375px` без горизонтального скролла (`scrollWidth <= innerWidth`).

---

## 6. Motion & 3D / Blender Direction
- **Micro-interactions:** Плавные аппаратные переходы `transition: all 300ms cubic-bezier(0.22, 1, 0.36, 1)` исключительно через свойства `transform` и `opacity`.
- **Tab Switching Animation:** Синхронный фейд-ин / фейд-аут фоновых баннеров `opacity-0` / `opacity-100` с продолжительностью `duration-700 ease-in-out`.
- **Card Hover Physics:** Деликатный вертикальный подъем `-translate-y-1` с усилением рассеянной тени `hover-whisper-shadow`.
- **Pulsing Halo Animation:** Бесконечная круговая пульсация кнопки онлайн-записи YClients через анимацию расширения кольца `animate-ping` / `.yButtonWave`.
- **Reduced Motion Support:** Все CSS-переходы и моргания отключаются при системной настройке пользователя `@media (prefers-reduced-motion: reduce)`.
- **3D & Studio Materials (Blender Guidelines):**
  - Материал брендового пластика: Base Color `#FCEA0E`, Roughness `0.35`, Specular `0.5`.
  - Материал архитектурного кирпича/бетона (Ремонт): Base Color `#FAF8F5`, Roughness `0.85`, Normal map с микропорами.
  - Освещение: Трехточечный мягкий студийный свет (Key Light 5500K warm white, Fill Light soft sky tint, Rim Light 10% golden yellow).

---

## 7. Anti-Patterns (Banned AI Clichés)
- ❌ **Никаких фиолетово-розовых или неоновых AI-градиентов:** Палитра строго функциональна (солнечный желтый `#FCEA0E`, глубокий графит `#0F172A`, теплый амбер `#D97706`).
- ❌ **Никаких эмодзи вместо системных пиктограмм:** Используются исключительно векторные SVG и глифы шрифта `'Material Symbols Outlined'`.
- ❌ **Никаких трех безликих одинаковых карточек в ряд:** Карточка «Генеральная уборка» выделена золотой границей `border-2 border-[#FCEA0E]` и акцентным бейджем «Хит выбор клиентов».
- ❌ **Никакого слепящего чистого черного `#000000` в наборном тексте:** Основной текст использует благородные оттенки сланца `#0F172A`, `#334155`, `#475569`.
- ❌ **Никаких выдуманных отзывов и фейковых оценок:** Используются исключительно дословные реальные отзывы и честный рейтинг 4,5 на Яндекс Картах реального филиала компании в БЦ «Искра-Парк» (ID `131150247492`).

---

## 8. Pre-Delivery Checklist
- [x] Контрастность текста соответствует стандарту WCAG AA (минимум 4.5:1 для обычного текста и 3:1 для крупного).
- [x] Курсор-указатель `cursor-pointer` явно определен на всех интерактивных элементах, кнопках и ссылках.
- [x] Заголовки используют `text-wrap: balance`, теги и плашки не ломают сетку на ширине `375px`.
- [x] Адаптивность проверена на контрольных брейкпоинтах `375px`, `768px`, `1024px`, `1440px` — горизонтальный скролл полностью отсутствует (`scrollWidth <= innerWidth`).
- [x] Цветовые токены, шрифты и шкала спейсинга синхронизированы с фактическим кодом `index.html`.
- [x] Все юридические модальные окна (`#offer-modal`, `#privacy-modal`, `#consent-modal`) и Cookie-баннер оснащены доступными кнопками закрытия.
