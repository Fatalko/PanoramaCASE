# PanoramaCASEβ

[![PanoramaCASEβ в сборе · Assembled PanoramaCASEβ](./images/panoramacase.webp)](https://fatalko.github.io/PanoramaCASE/)

**[Открыть сайт · View live site](https://fatalko.github.io/PanoramaCASE/)** · [English](#english) · [Печатные детали · Printed parts](#printed-parts) · [Дорожная карта · Roadmap](./ROADMAP.md) · [Обсуждения · Discussions](https://github.com/Fatalko/PanoramaCASE/discussions)

PanoramaCASEβ — открытый компьютерный корпус с модульной рамой для 3D-печати. Радиатор стоит вертикально рядом с материнской платой, видеокарта лежит на отдельной опоре, а каждый из шести накопителей установлен в собственной съёмной кассете.

На сайте можно увеличить любой из трёх ракурсов — корпус в сборе, вид со стороны кабелей и раму без комплектующих. В разделе **«Комплектующие»** показано, как установлен каждый узел.

## Дорожная карта

**Сейчас** разрабатываем кнопку включения ПК. В [модели кнопки v7](./images/button.webp) проверили ход кейкапа 4 мм. Впереди — крепление к раме. Для сборки корпуса подготовим пошаговую инструкцию со схемами.

**В планах** — генераторы опор и держателей для видеокарт, кабелей, блоков питания и материнских плат, печать всего корпуса с подгонкой деталей и примеркой всех комплектующих, быстросъёмные фиксаторы, крепления для USB и аксессуаров, а также варианты установки радиатора над платой.

[Все этапы](./ROADMAP.md) · [Посмотреть на сайте](https://fatalko.github.io/PanoramaCASE/#roadmap)

## Как предложить изменение

Если хотите сначала обсудить идею, откройте [Discussions → Ideas](https://github.com/Fatalko/PanoramaCASE/discussions/categories/ideas). Вопросы по проекту можно задать в [Q&A](https://github.com/Fatalko/PanoramaCASE/discussions/categories/q-a).

1. Войдите в GitHub и проверьте [дорожную карту](./ROADMAP.md) и [открытые запросы](https://github.com/Fatalko/PanoramaCASE/issues). Если похожий запрос уже есть, добавьте детали в комментарии к нему.
2. [Откройте форму запроса на изменение](https://github.com/Fatalko/PanoramaCASE/issues/new?template=change-ru.yml). Её также можно найти через **Issues → New issue → Запрос на изменение (RU)**.
3. Дайте запросу короткое название, например «Опора для двухслотовой видеокарты». Укажите узел, опишите проблему и желаемый результат. Для проверки совместимости пригодятся модель комплектующего, размеры в миллиметрах, фото или эскиз.
4. Нажмите **Create issue**. Обсуждение и ответы будут доступны в созданном запросе. Для каждой отдельной задачи создавайте свой запрос.

Запросы и вложения публичны. Не прикладывайте личные данные и закрытые CAD-файлы. Чтобы предложить изменение, достаточно описания.

## Конфигурация в модели

| Узел | Модель или конфигурация |
| --- | --- |
| Материнская плата | GIGABYTE X870 GAMING WIFI6 |
| Видеокарта | AORUS RTX 5080 MASTER ICE |
| Жидкостное охлаждение | ARCTIC Liquid Freezer III Pro 420 · 3 × 140 мм |
| Блок питания | LIAN LI SX1200P |
| Накопители | 3 × HDD 3,5″ и 3 × SSD 2,5″ |

## Совместимость

- **Держатель видеокарты** пока разработан только для **AORUS RTX 5080 MASTER ICE**. Совместимость с другими моделями не подтверждена.
- **Гребёнки кабелей БП** требуют кабелей с раздельными изолированными жилами. Каждая жила проходит через своё отверстие.

## Публичная версия

Рендеры созданы по модели Autodesk Fusion **v256** по состоянию на 19 декабря 2026 года. В репозитории опубликована готовая страница [index.html](./index.html) со встроенными изображениями. Для просмотра без интернета скачайте этот файл и откройте его в браузере.

Исходники проекта, 3D-геометрия и файлы для печати в публичную сборку не входят.

---

## English

**[Explore PanoramaCASEβ](https://fatalko.github.io/PanoramaCASE/)** · Select **EN** in the header. [View all 51 printed parts](#printed-parts).

PanoramaCASEβ is an open-frame PC case built around a modular, 3D-printable frame. A vertical radiator sits beside the motherboard, the graphics card rests on a dedicated support, and each of the six drives has its own removable tray.

The gallery shows the assembled case, cable routing and bare frame. Enlarge any view for a closer look, or open **Components** to see how each part mounts.

### Roadmap

**Current focus** — designing the PC power button around a keyboard switch and keycap. The [v7 button assembly](./images/button.webp) clears 4 mm of travel in CAD. We’ll also prepare a step-by-step assembly guide with diagrams.

**Planned** — mounting part generators for GPUs, cables, PSUs and motherboards, a full case print and test fit of all parts and hardware, quick-release fasteners, USB and accessory mounts, and radiator placement above the motherboard.

[Full roadmap](./ROADMAP.md#english) · [View on the site](https://fatalko.github.io/PanoramaCASE/#roadmap)

### How to request a change

To discuss an early idea, start in [Discussions → Ideas](https://github.com/Fatalko/PanoramaCASE/discussions/categories/ideas). For project questions, use [Q&A](https://github.com/Fatalko/PanoramaCASE/discussions/categories/q-a).

1. Sign in to GitHub and check the [roadmap](./ROADMAP.md#english) and [open issues](https://github.com/Fatalko/PanoramaCASE/issues). If a similar request exists, add your details in a comment.
2. [Open the change request form](https://github.com/Fatalko/PanoramaCASE/issues/new?template=change-en.yml) or go to **Issues → New issue → Change request (EN)**.
3. Use a short title such as “Support for a dual-slot GPU”. Name the part, describe the problem and explain what you want to change. For fit questions, include the hardware model, dimensions in millimeters and a photo or sketch if available.
4. Select **Create issue**. Follow the discussion in that issue and open a separate request for each independent change.

Issues and attachments are public. Keep personal information and private CAD files out of your submission. A written description is enough.

### Hardware in the CAD model

| Component | Model or configuration |
| --- | --- |
| Motherboard | GIGABYTE X870 GAMING WIFI6 |
| Graphics card | AORUS RTX 5080 MASTER ICE |
| Liquid cooling | ARCTIC Liquid Freezer III Pro 420 · 3 × 140 mm fans |
| Power supply | LIAN LI SX1200P |
| Storage | 3 × 3.5″ HDDs and 3 × 2.5″ SSDs |

### Compatibility

- **GPU support** — currently designed only for the **AORUS RTX 5080 MASTER ICE**. Fit with other cards has not been verified.
- **PSU cable combs** — require separate, individually insulated wires. Each wire passes through its own hole.

### Public release

The renders show Autodesk Fusion model **v256** as of 19 December 2026. To browse offline, download [index.html](./index.html) and open it in a browser. All images used by the site are embedded in the page.

The public release excludes project source files, 3D geometry and print files.

## Printed parts

**Печатные детали · 51**

Рама показана в графитовом цвете, фиксаторы выделены оранжевым. Раскройте узел и нажмите на изображение, чтобы увеличить его. Масштаб у каждой детали свой.

The frame is shown in graphite with orange retainers. Expand a group and select an image to enlarge it. Each part is scaled independently.

<details open>
<summary><strong>Основание и стойка радиатора · Base and radiator stand</strong> (6)</summary>

| | |
|:---:|:---:|
| [![Основание у БП · PSU base](./images/parts/p01.webp)](./images/parts/p01.webp)<br>**Основание у БП**<br>PSU base | [![Основание у накопителей · Drive-side base](./images/parts/p02.webp)](./images/parts/p02.webp)<br>**Основание у накопителей**<br>Drive-side base |
| [![Шпонка основания · Base key](./images/parts/p03.webp)](./images/parts/p03.webp)<br>**Шпонка основания**<br>Base key | [![Подставка радиатора · Radiator stand](./images/parts/p10.webp)](./images/parts/p10.webp)<br>**Подставка радиатора**<br>Radiator stand |
| [![Держатель радиатора · Radiator bracket](./images/parts/p11.webp)](./images/parts/p11.webp)<br>**Держатель радиатора**<br>Radiator bracket | [![Кабельная проходка · Cable pass-through](./images/parts/p07.webp)](./images/parts/p07.webp)<br>**Кабельная проходка**<br>Cable pass-through |

</details>

<details>
<summary><strong>Держатели платы и соединения · Motherboard brackets and joints</strong> (9)</summary>

| | |
|:---:|:---:|
| [![Держатель платы №1 · Motherboard bracket #1](./images/parts/p04.webp)](./images/parts/p04.webp)<br>**Держатель платы №1**<br>Motherboard bracket #1 | [![Держатель платы №2 · Motherboard bracket #2](./images/parts/p05.webp)](./images/parts/p05.webp)<br>**Держатель платы №2**<br>Motherboard bracket #2 |
| [![Шпонка стыка №1 · Joint key #1](./images/parts/p16.webp)](./images/parts/p16.webp)<br>**Шпонка стыка №1**<br>Joint key #1 | [![Шпонка стыка №2 · Joint key #2](./images/parts/p17.webp)](./images/parts/p17.webp)<br>**Шпонка стыка №2**<br>Joint key #2 |
| [![Шпонка стыка №3 · Joint key #3](./images/parts/p18.webp)](./images/parts/p18.webp)<br>**Шпонка стыка №3**<br>Joint key #3 | [![Стопор шпонки №1 · Key retainer #1](./images/parts/p19.webp)](./images/parts/p19.webp)<br>**Стопор шпонки №1**<br>Key retainer #1 |
| [![Стопор шпонки №2 · Key retainer #2](./images/parts/p20.webp)](./images/parts/p20.webp)<br>**Стопор шпонки №2**<br>Key retainer #2 | [![Стопор шпонки №3 · Key retainer #3](./images/parts/p21.webp)](./images/parts/p21.webp)<br>**Стопор шпонки №3**<br>Key retainer #3 |
| [![Съёмный стопор МП1 · Removable retainer for bracket #1](./images/parts/p51.webp)](./images/parts/p51.webp)<br>**Съёмный стопор МП1**<br>Removable retainer for bracket #1 | |

</details>

<details>
<summary><strong>Опора видеокарты · GPU support</strong> (10)</summary>

| | |
|:---:|:---:|
| [![Держатель I/O видеокарты · GPU I/O bracket](./images/parts/p06.webp)](./images/parts/p06.webp)<br>**Держатель I/O видеокарты**<br>GPU I/O bracket | [![Угловая защёлка GPU · GPU corner latch](./images/parts/p30.webp)](./images/parts/p30.webp)<br>**Угловая защёлка GPU**<br>GPU corner latch |
| [![Опора GPU · низ у портов · GPU support · lower port end](./images/parts/p22.webp)](./images/parts/p22.webp)<br>**Опора GPU · низ у портов**<br>GPU support · lower port end | [![Опора GPU · верх у портов · GPU support · upper port end](./images/parts/p23.webp)](./images/parts/p23.webp)<br>**Опора GPU · верх у портов**<br>GPU support · upper port end |
| [![Опора GPU · низ у торца · GPU support · lower far end](./images/parts/p25.webp)](./images/parts/p25.webp)<br>**Опора GPU · низ у торца**<br>GPU support · lower far end | [![Опора GPU · верх у торца · GPU support · upper far end](./images/parts/p24.webp)](./images/parts/p24.webp)<br>**Опора GPU · верх у торца**<br>GPU support · upper far end |
| [![Перемычка GPU у платы · GPU crossbar · board side](./images/parts/p26.webp)](./images/parts/p26.webp)<br>**Перемычка GPU у платы**<br>GPU crossbar · board side | [![Перемычка GPU у стенки · GPU crossbar · outer side](./images/parts/p27.webp)](./images/parts/p27.webp)<br>**Перемычка GPU у стенки**<br>GPU crossbar · outer side |
| [![Верхняя перемычка GPU у платы · Upper GPU crossbar · board side](./images/parts/p28.webp)](./images/parts/p28.webp)<br>**Верхняя перемычка GPU у платы**<br>Upper GPU crossbar · board side | [![Верхняя перемычка GPU у стенки · Upper GPU crossbar · outer side](./images/parts/p29.webp)](./images/parts/p29.webp)<br>**Верхняя перемычка GPU у стенки**<br>Upper GPU crossbar · outer side |

</details>

<details>
<summary><strong>Боковые гребёнки и защёлки · Side combs and latches</strong> (6)</summary>

| | |
|:---:|:---:|
| [![Гребёнка ATX 24 · 24-pin ATX comb](./images/parts/p08.webp)](./images/parts/p08.webp)<br>**Гребёнка ATX 24**<br>24-pin ATX comb | [![Гребёнка 12V-2×6 · 12V-2×6 comb](./images/parts/p09.webp)](./images/parts/p09.webp)<br>**Гребёнка 12V-2×6**<br>12V-2×6 comb |
| [![Защёлка ATX №1 · ATX latch #1](./images/parts/p12.webp)](./images/parts/p12.webp)<br>**Защёлка ATX №1**<br>ATX latch #1 | [![Защёлка ATX №2 · ATX latch #2](./images/parts/p13.webp)](./images/parts/p13.webp)<br>**Защёлка ATX №2**<br>ATX latch #2 |
| [![Защёлка ATX №5 · ATX latch #5](./images/parts/p14.webp)](./images/parts/p14.webp)<br>**Защёлка ATX №5**<br>ATX latch #5 | [![Защёлка ATX №6 · ATX latch #6](./images/parts/p15.webp)](./images/parts/p15.webp)<br>**Защёлка ATX №6**<br>ATX latch #6 |

</details>

<details>
<summary><strong>Задняя стойка и питание EPS · Rear support and EPS routing</strong> (12)</summary>

| | |
|:---:|:---:|
| [![Общая рамка К2 и К3 · K2 and K3 frame](./images/parts/p31.webp)](./images/parts/p31.webp)<br>**Общая рамка К2 и К3**<br>K2 and K3 frame | [![К2 · съёмный клин · K2 · removable wedge](./images/parts/p50.webp)](./images/parts/p50.webp)<br>**К2 · съёмный клин**<br>K2 · removable wedge |
| [![Задняя гребёнка ATX 24 · Rear 24-pin ATX comb](./images/parts/p32.webp)](./images/parts/p32.webp)<br>**Задняя гребёнка ATX 24**<br>Rear 24-pin ATX comb | [![Задняя гребёнка 12V-2×6 · Rear 12V-2×6 comb](./images/parts/p33.webp)](./images/parts/p33.webp)<br>**Задняя гребёнка 12V-2×6**<br>Rear 12V-2×6 comb |
| [![Задняя защёлка ATX №1 · Rear ATX latch #1](./images/parts/p34.webp)](./images/parts/p34.webp)<br>**Задняя защёлка ATX №1**<br>Rear ATX latch #1 | [![Задняя защёлка ATX №2 · Rear ATX latch #2](./images/parts/p35.webp)](./images/parts/p35.webp)<br>**Задняя защёлка ATX №2**<br>Rear ATX latch #2 |
| [![Задняя защёлка ATX №3 · Rear ATX latch #3](./images/parts/p36.webp)](./images/parts/p36.webp)<br>**Задняя защёлка ATX №3**<br>Rear ATX latch #3 | [![К3 · защёлка EPS · K3 · EPS latch](./images/parts/p37.webp)](./images/parts/p37.webp)<br>**К3 · защёлка EPS**<br>K3 · EPS latch |
| [![К3 · гребёнка EPS · K3 · EPS comb](./images/parts/p38.webp)](./images/parts/p38.webp)<br>**К3 · гребёнка EPS**<br>K3 · EPS comb | [![К4 · рамка EPS · K4 · EPS frame](./images/parts/p47.webp)](./images/parts/p47.webp)<br>**К4 · рамка EPS**<br>K4 · EPS frame |
| [![К4 · гребёнка EPS · K4 · EPS comb](./images/parts/p48.webp)](./images/parts/p48.webp)<br>**К4 · гребёнка EPS**<br>K4 · EPS comb | [![К4 · защёлка EPS · K4 · EPS latch](./images/parts/p49.webp)](./images/parts/p49.webp)<br>**К4 · защёлка EPS**<br>K4 · EPS latch |

</details>

<details>
<summary><strong>Кассеты накопителей · Drive trays</strong> (8)</summary>

| | |
|:---:|:---:|
| [![Основание кассет · Drive tray base](./images/parts/p46.webp)](./images/parts/p46.webp)<br>**Основание кассет**<br>Drive tray base | [![Стопор площадки · Tray base retainer](./images/parts/p41.webp)](./images/parts/p41.webp)<br>**Стопор площадки**<br>Tray base retainer |
| [![Кассета HDD №1 · HDD tray #1](./images/parts/p39.webp)](./images/parts/p39.webp)<br>**Кассета HDD №1**<br>HDD tray #1 | [![Кассета SSD №1 · SSD tray #1](./images/parts/p40.webp)](./images/parts/p40.webp)<br>**Кассета SSD №1**<br>SSD tray #1 |
| [![Кассета HDD №2 · HDD tray #2](./images/parts/p42.webp)](./images/parts/p42.webp)<br>**Кассета HDD №2**<br>HDD tray #2 | [![Кассета SSD №2 · SSD tray #2](./images/parts/p44.webp)](./images/parts/p44.webp)<br>**Кассета SSD №2**<br>SSD tray #2 |
| [![Кассета HDD №3 · HDD tray #3](./images/parts/p43.webp)](./images/parts/p43.webp)<br>**Кассета HDD №3**<br>HDD tray #3 | [![Кассета SSD №3 · SSD tray #3](./images/parts/p45.webp)](./images/parts/p45.webp)<br>**Кассета SSD №3**<br>SSD tray #3 |

</details>
