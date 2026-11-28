---
navigation:
  parent: enderdrives_intro/enderdrives_intro-index.md
  title: Ендерова предметна комірка
  icon: enderdrives:ender_disk_1k
categories:
  - enderdrives
item_ids:
  - enderdrives:ender_disk_1k
  - enderdrives:ender_disk_4k
  - enderdrives:ender_disk_16k
  - enderdrives:ender_disk_64k
  - enderdrives:ender_disk_256k
  - enderdrives:ender_disk_creative
  - enderdrives:ender_fluid_disk_1k
  - enderdrives:ender_fluid_disk_4k
  - enderdrives:ender_fluid_disk_16k
  - enderdrives:ender_fluid_disk_64k
  - enderdrives:ender_fluid_disk_256k
  - enderdrives:ender_fluid_disk_creative
---

# Ender Drives

Ender Drives — це потужні накопичувачі, що забезпечують глобальну синхронізовану систему зберігання даних у системах ME, вимірах і навіть між різними гравцями за допомогою частот.  

<Row gap="10">
  <Column>
    <ItemImage id="enderdrives:ender_disk_1k" />
  </Column>
  <Column>
    <ItemLink id="enderdrives:ender_disk_1k" />
  </Column>
</Row>

<Row gap="10">
  <Column>
    <ItemImage id="enderdrives:ender_disk_4k" />
  </Column>
  <Column>
    <ItemLink id="enderdrives:ender_disk_4k" />
  </Column>
</Row>

<Row gap="10">
  <Column>
    <ItemImage id="enderdrives:ender_disk_16k" />
  </Column>
  <Column>
    <ItemLink id="enderdrives:ender_disk_16k" />
  </Column>
</Row>

<Row gap="10">
  <Column>
    <ItemImage id="enderdrives:ender_disk_64k" />
  </Column>
  <Column>
    <ItemLink id="enderdrives:ender_disk_64k" />
  </Column>
</Row>

<Row gap="10">
  <Column>
    <ItemImage id="enderdrives:ender_disk_256k" />
  </Column>
  <Column>
    <ItemLink id="enderdrives:ender_disk_256k" />
  </Column>
</Row>

<Row gap="10">
  <Column>
    <ItemImage id="enderdrives:ender_fluid_disk_1k" />
  </Column>
  <Column>
    <ItemLink id="enderdrives:ender_fluid_disk_1k" />
  </Column>
</Row>

<Row gap="10">
  <Column>
    <ItemImage id="enderdrives:ender_fluid_disk_4k" />
  </Column>
  <Column>
    <ItemLink id="enderdrives:ender_fluid_disk_4k" />
  </Column>
</Row>

<Row gap="10">
  <Column>
    <ItemImage id="enderdrives:ender_fluid_disk_16k" />
  </Column>
  <Column>
    <ItemLink id="enderdrives:ender_fluid_disk_16k" />
  </Column>
</Row>

<Row gap="10">
  <Column>
    <ItemImage id="enderdrives:ender_fluid_disk_64k" />
  </Column>
  <Column>
    <ItemLink id="enderdrives:ender_fluid_disk_64k" />
  </Column>
</Row>

<Row gap="10">
  <Column>
    <ItemImage id="enderdrives:ender_fluid_disk_256k" />
  </Column>
  <Column>
    <ItemLink id="enderdrives:ender_fluid_disk_256k" />
  </Column>
</Row>


---

## Як це працює
Кожен ендеровий накопичувач налаштовується з урахуванням частоти, доступу та режиму роботи.
- **Частота**: Накопичувачі з однаковою частотою використовують спільний інвентар.
- **Доступ**: Визначає, хто має доступ до комірки (загальний, приватний або командний).
- **Режим**: Визначає напрямок руху речей (двонапрямний, вхід, вихід). 

Усі накопичувачі з однаковою частотою та доступом матимуть доступ до одного й того самого **віртуального сховища**, незалежно від їхнього місцеперебування.

---

## Обмеження типів
На відміну від традиційних приводів AE2, обмеження EnderDrives базується виключно на типах.  З огляду на спосіб зберігання речей на серверній стороні, єдиним жорстким обмеженням є кількість типів.  Ви можете буквально зберігати до 2^63 - 1 або 9 223 372 036 854 775 807 речей для кожного типу.  Але будьте обережні: енергоспоживання зростатиме пропорційно до кількості речей, що зберігаються на приводі з цією частотою!

Кожен сервер має свою межу навантаження, після досягнення якої починається перевантаження.  Ви можете протестувати свій сервер за допомогою команди autobenchmark.  Для отримання точних результатів необхідно відкрити термінал із коміркою у Приватному режимі із заданою частотою. Тест триватиме доти, доки показник TPS не впаде нижче 18.  Це може зайняти кілька хвилин.

Мій особистий середній показник становить приблизно 275 000 типів. 275 000/255 ≈ 1078. Це означає, що мені довелося б заповнити 107,8 ME приводів повними 256К ендеровими комірками, перш ніж я почав би помічати проблеми з продуктивністю. Я бачив як вищі, так і нижчі рекомендовані максимальні значення кількості введених предметів. Цей ліміт є спільним для всіх гравців, які використовують накопичувачі в одному світі.

---

## Режими комірок
Для кожної комірки можна вибрати один із трьох режимів **передачі**:

- ![PEGui1](../pic/transport_bidirectional_alt.png) **Двонапрямний** _(усталений)_  
  Стандартна робота ME привода. Дозволяє вільно складати та вилучати предмети.


- ![PEGui1](../pic/transport_input_alt.png) **Тільки введення**  
  Предмети можна складати, але не вилучати. Це корисно для буферів або синхронізації вхідних речей.


- ![PEGui1](../pic/transport_output_alt.png) **Тільки виведення**  
  Предмети можна вилучати, але не складати. Чудово підходить для буферів виводу або доступу «тільки для читання».

---

## Доступ та приватність

Кожна комірка також має набір **прав доступу**, який визначає, хто може отримати доступ до вмісту:
-  **Глобальний** _(усталений)_  
   Для всіх! Будь-який гравець, який використовує ту саму частоту, може отримати доступ до цього спільного інвентарю.


-  **Приватний**  
  Прив'язується до вашого UUID. Тільки ви можете створювати комірки для доступу до цієї частоти. Будь-який інший користувач вашої МЕ системи все одно матиме доступ до цього сховища


-  **Команда**  
  Прив'язується до вашої команди FTB. Усі члени команди можуть створювати комірки з доступом на однаковій частоті.

