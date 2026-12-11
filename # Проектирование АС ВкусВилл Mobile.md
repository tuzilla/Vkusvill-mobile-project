## 1. ER-диаграмма и модель данных
### 1.1. Перечень сущностей

В рамках проектирования базы данных АС «ВкусВилл Mobile» выделены следующие основные сущности.

| №   | Сущность         | Назначение                                   |
| --- | ---------------- | -------------------------------------------- |
| 1   | User             | Хранение сведений о пользователях приложения |
| 2   | Address          | Хранение адресов пользователей               |
| 3   | Product          | Хранение информации о товарах                |
| 4   | Category         | Хранение категорий товаров                   |
| 5   | ProductCategory  | Связь товаров с категориями                  |
| 6   | Cart             | Хранение корзин пользователей                |
| 7   | CartItem         | Хранение товаров, добавленных в корзину      |
| 8   | Favorite         | Хранение избранных товаров пользователей     |
| 9   | ShoppingList     | Хранение пользовательских списков покупок    |
| 10  | ShoppingListItem | Хранение товаров в списках покупок           |
| 11  | CustomerOrder    | Хранение информации о заказах                |
| 12  | OrderItem        | Хранение состава заказов                     |
| 13  | Payment          | Хранение информации об оплате                |
| 14  | Delivery         | Хранение информации о доставке               |
| 15  | PickupPoint      | Хранение пунктов самовывоза                  |
| 16  | Warehouse        | Хранение сведений о складах                  |
| 17  | ProductStock     | Хранение информации об остатках товаров      |
| 18  | LoyaltyAccount   | Хранение данных о бонусном счёте             |
| 19  | Review           | Хранение отзывов и оценок товаров            |
| 20  | PromoCode        | Хранение сведений о промокодах               |
| 21  | Notification     | Хранение уведомлений пользователей           |
| 22  | SupportRequest   | Хранение обращений в службу поддержки        |

### 1.2. ER-диаграмма


```mermaid
erDiagram
    USER ||--o{ ADDRESS : has
    USER ||--o| CART : owns
    USER ||--o{ CUSTOMER_ORDER : places
    USER ||--o{ FAVORITE : has
    USER ||--o{ SHOPPING_LIST : creates
    USER ||--o| LOYALTY_ACCOUNT : owns
    USER ||--o{ NOTIFICATION : receives
    USER ||--o{ REVIEW : writes
    USER ||--o{ SUPPORT_REQUEST : submits

    CATEGORY o|--o{ CATEGORY : parent_of
    PRODUCT ||--o{ PRODUCT_CATEGORY : assigned_to
    CATEGORY ||--o{ PRODUCT_CATEGORY : includes
    PRODUCT ||--o{ REVIEW : receives

    CART ||--o{ CART_ITEM : contains
    PRODUCT ||--o{ CART_ITEM : added_to
    PRODUCT ||--o{ FAVORITE : saved_as

    SHOPPING_LIST ||--o{ SHOPPING_LIST_ITEM : contains
    PRODUCT ||--o{ SHOPPING_LIST_ITEM : included_in

    CUSTOMER_ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : ordered_as
    CUSTOMER_ORDER ||--o{ PAYMENT : has
    CUSTOMER_ORDER ||--o| DELIVERY : has
    PROMO_CODE o|--o{ CUSTOMER_ORDER : applied_to

    ADDRESS o|--o{ DELIVERY : destination
    PICKUP_POINT o|--o{ DELIVERY : pickup

    WAREHOUSE ||--o{ PRODUCT_STOCK : stores
    PRODUCT ||--o{ PRODUCT_STOCK : stocked
```

### 1.3. Атрибуты сущностей

#### 1.3.1. Сущность User (пользователь)

Сущность User предназначена для хранения основных сведений о зарегистрированных пользователях приложения.

| Атрибут | Тип данных | Ограничения | Описание |
|---|---|---|---|
| user_id | BIGINT | PK, NOT NULL | Уникальный идентификатор пользователя |
| phone | VARCHAR(20) | NOT NULL, UNIQUE | Номер телефона пользователя |
| email | VARCHAR(255) | UNIQUE | Адрес электронной почты |
| password_hash | VARCHAR(255) | NOT NULL | Хеш пароля пользователя |
| first_name | VARCHAR(100) | | Имя пользователя |
| last_name | VARCHAR(100) | | Фамилия пользователя |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата и время регистрации |
| is_active | BOOLEAN | NOT NULL, DEFAULT TRUE | Признак активности учётной записи |

#### 1.3.2. Сущность Address (адрес)

Сущность Address предназначена для хранения адресов доставки, указанных пользователями приложения. Один пользователь может сохранить несколько адресов.

| Атрибут | Тип данных | Ограничения | Описание |
|---|---|---|---|
| address_id | BIGINT | PK, NOT NULL | Уникальный идентификатор адреса |
| user_id | BIGINT | FK, NOT NULL | Идентификатор пользователя |
| city | VARCHAR(100) | NOT NULL | Населённый пункт |
| street | VARCHAR(150) | NOT NULL | Название улицы |
| house | VARCHAR(20) | NOT NULL | Номер дома |
| apartment | VARCHAR(20) | | Номер квартиры |
| entrance | VARCHAR(20) | | Номер подъезда |
| floor | VARCHAR(10) | | Этаж |
| comment | TEXT | | Дополнительная информация для курьера |
| is_default | BOOLEAN | NOT NULL, DEFAULT FALSE | Признак основного адреса |

#### 1.3.3. Сущность Product (товар)

Сущность Product предназначена для хранения основной информации о товарах, представленных в каталоге приложения.

| Атрибут | Тип данных | Ограничения | Описание |
|---|---|---|---|
| product_id | BIGINT | PK, NOT NULL | Уникальный идентификатор товара |
| name | VARCHAR(255) | NOT NULL | Наименование товара |
| description | TEXT | | Описание товара |
| manufacturer | VARCHAR(255) | | Производитель товара |
| composition | TEXT | | Состав товара |
| weight | VARCHAR(50) | | Масса или объём товара |
| price | NUMERIC(10,2) | NOT NULL | Цена товара |
| image_url | TEXT | | Ссылка на изображение товара |
| barcode | VARCHAR(50) | UNIQUE | Штрихкод товара |
| is_active | BOOLEAN | NOT NULL, DEFAULT TRUE | Признак доступности товара в каталоге |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата добавления товара |

#### 1.3.4. Сущность Category (категория)

Сущность Category предназначена для хранения категорий, используемых для группировки товаров в каталоге приложения.

| Атрибут | Тип данных | Ограничения | Описание |
|---|---|---|---|
| category_id | BIGINT | PK, NOT NULL | Уникальный идентификатор категории |
| name | VARCHAR(150) | NOT NULL, UNIQUE | Название категории |
| description | TEXT | | Описание категории |
| parent_category_id | BIGINT | FK | Идентификатор родительской категории |
| is_active | BOOLEAN | NOT NULL, DEFAULT TRUE | Признак активности категории |
#### 1.3.5. Сущность ProductCategory (связь товара с категорией)

Сущность ProductCategory предназначена для реализации связи между товарами и категориями. Она позволяет одному товару относиться к нескольким категориям, а одной категории содержать несколько товаров.

|Атрибут|Тип данных|Ограничения|Описание|
|---|---|---|---|
|product_id|BIGINT|PK, FK, NOT NULL|Идентификатор товара|
|category_id|BIGINT|PK, FK, NOT NULL|Идентификатор категории|

Для данной сущности используется составной первичный ключ, включающий поля `product_id` и `category_id`. Оба поля одновременно являются внешними ключами, ссылающимися на таблицы `products` и `categories` соответственно.

#### 1.3.6. Сущность Cart (корзина)

Сущность Cart предназначена для хранения корзины покупок пользователя. Для каждого пользователя предусматривается одна основная корзина.

| Атрибут | Тип данных | Ограничения | Описание |
|---|---|---|---|
| cart_id | BIGINT | PK, NOT NULL | Уникальный идентификатор корзины |
| user_id | BIGINT | FK, NOT NULL, UNIQUE | Идентификатор владельца корзины |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата создания корзины |
| updated_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата последнего изменения корзины |

#### 1.3.7. Сущность CartItem (товар в корзине)

Сущность CartItem предназначена для хранения перечня товаров, добавленных пользователем в корзину, а также их количества.

| Атрибут | Тип данных | Ограничения | Описание |
|---|---|---|---|
| cart_item_id | BIGINT | PK, NOT NULL | Уникальный идентификатор позиции корзины |
| cart_id | BIGINT | FK, NOT NULL | Идентификатор корзины |
| product_id | BIGINT | FK, NOT NULL | Идентификатор товара |
| quantity | INTEGER | NOT NULL, DEFAULT 1 | Количество единиц товара |
| added_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата добавления товара |

Дополнительно для пары cart_id и product_id устанавливается ограничение UNIQUE, предотвращающее появление нескольких одинаковых позиций одного товара в одной корзине.

#### 1.3.8. Сущность Favorite (избранное)

Сущность Favorite предназначена для хранения информации о товарах, добавленных пользователями в избранное.

| Атрибут | Тип данных | Ограничения | Описание |
|---|---|---|---|
| favorite_id | BIGINT | PK, NOT NULL | Уникальный идентификатор записи |
| user_id | BIGINT | FK, NOT NULL | Идентификатор пользователя |
| product_id | BIGINT | FK, NOT NULL | Идентификатор избранного товара |
| added_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата добавления товара |

Для пары user_id и product_id устанавливается ограничение UNIQUE, чтобы один пользователь не мог добавить один и тот же товар в избранное несколько раз.

#### 1.3.9. Сущность ShoppingList (список покупок)

Сущность ShoppingList предназначена для хранения созданных пользователями списков покупок.

| Атрибут | Тип данных | Ограничения | Описание |
|---|---|---|---|
| shopping_list_id | BIGINT | PK, NOT NULL | Уникальный идентификатор списка |
| user_id | BIGINT | FK, NOT NULL | Идентификатор владельца списка |
| name | VARCHAR(150) | NOT NULL | Название списка |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата создания списка |
| updated_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата последнего изменения списка |

#### 1.3.10. Сущность ShoppingListItem (товар в списке покупок)

Сущность ShoppingListItem предназначена для хранения товаров, включённых пользователем в конкретный список покупок.

| Атрибут | Тип данных | Ограничения | Описание |
|---|---|---|---|
| shopping_list_item_id | BIGINT | PK, NOT NULL | Уникальный идентификатор позиции |
| shopping_list_id | BIGINT | FK, NOT NULL | Идентификатор списка покупок |
| product_id | BIGINT | FK, NOT NULL | Идентификатор товара |
| quantity | INTEGER | NOT NULL, DEFAULT 1 | Планируемое количество товара |
| is_purchased | BOOLEAN | NOT NULL, DEFAULT FALSE | Признак приобретения товара |

Для пары shopping_list_id и product_id устанавливается ограничение UNIQUE.

#### 1.3.11. Сущность CustomerOrder (заказ)

Сущность CustomerOrder предназначена для хранения информации о заказах, оформленных пользователями приложения.

| Атрибут | Тип данных | Ограничения | Описание |
|---|---|---|---|
| order_id | BIGINT | PK, NOT NULL | Уникальный идентификатор заказа |
| user_id | BIGINT | FK, NOT NULL | Идентификатор пользователя, оформившего заказ |
| promo_code_id | BIGINT | FK | Идентификатор применённого промокода |
| order_number | VARCHAR(50) | NOT NULL, UNIQUE | Номер заказа |
| status | VARCHAR(30) | NOT NULL | Текущий статус заказа |
| total_amount | NUMERIC(10,2) | NOT NULL | Итоговая стоимость заказа |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата и время оформления заказа |
| updated_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата последнего изменения заказа |

#### 1.3.12. Сущность OrderItem (позиция заказа)

Сущность OrderItem предназначена для хранения перечня товаров, включённых в заказ, их количества и стоимости на момент оформления заказа.

| Атрибут | Тип данных | Ограничения | Описание |
|---|---|---|---|
| order_item_id | BIGINT | PK, NOT NULL | Уникальный идентификатор позиции заказа |
| order_id | BIGINT | FK, NOT NULL | Идентификатор заказа |
| product_id | BIGINT | FK, NOT NULL | Идентификатор товара |
| product_name | VARCHAR(255) | NOT NULL | Наименование товара на момент оформления |
| quantity | INTEGER | NOT NULL | Количество единиц товара |
| unit_price | NUMERIC(10,2) | NOT NULL | Цена одной единицы товара на момент оформления |
| subtotal | NUMERIC(10,2) | NOT NULL | Стоимость позиции с учётом количества |

#### 1.3.13. Сущность Payment (оплата)

Сущность Payment предназначена для хранения информации о платежах, связанных с оформленными заказами.

| Атрибут | Тип данных | Ограничения | Описание |
|---|---|---|---|
| payment_id | BIGINT | PK, NOT NULL | Уникальный идентификатор платежа |
| order_id | BIGINT | FK, NOT NULL | Идентификатор оплачиваемого заказа |
| amount | NUMERIC(10,2) | NOT NULL | Сумма платежа |
| payment_method | VARCHAR(50) | NOT NULL | Способ оплаты |
| payment_status | VARCHAR(30) | NOT NULL | Статус платежа |
| transaction_id | VARCHAR(255) | UNIQUE | Идентификатор транзакции платёжной системы |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата создания платежа |
| paid_at | TIMESTAMP | | Дата и время успешной оплаты |

#### 1.3.14. Сущность Delivery (доставка)

Сущность Delivery предназначена для хранения информации о доставке или самовывозе оформленного заказа.

| Атрибут | Тип данных | Ограничения | Описание |
|---|---|---|---|
| delivery_id | BIGINT | PK, NOT NULL | Уникальный идентификатор доставки |
| order_id | BIGINT | FK, NOT NULL, UNIQUE | Идентификатор заказа |
| address_id | BIGINT | FK | Адрес доставки |
| pickup_point_id | BIGINT | FK | Пункт самовывоза |
| delivery_type | VARCHAR(30) | NOT NULL | Способ получения заказа |
| delivery_status | VARCHAR(30) | NOT NULL | Текущий статус доставки |
| delivery_cost | NUMERIC(10,2) | NOT NULL, DEFAULT 0 | Стоимость доставки |
| planned_at | TIMESTAMP | | Планируемое время получения |
| completed_at | TIMESTAMP | | Фактическое время получения |

#### 1.3.15. Сущность PickupPoint (пункт самовывоза)

Сущность PickupPoint предназначена для хранения сведений о пунктах, доступных для самостоятельного получения заказов.

| Атрибут | Тип данных | Ограничения | Описание |
|---|---|---|---|
| pickup_point_id | BIGINT | PK, NOT NULL | Уникальный идентификатор пункта |
| name | VARCHAR(150) | NOT NULL | Название пункта |
| city | VARCHAR(100) | NOT NULL | Населённый пункт |
| street | VARCHAR(150) | NOT NULL | Улица |
| house | VARCHAR(20) | NOT NULL | Номер дома |
| opening_hours | VARCHAR(255) | | Часы работы |
| is_active | BOOLEAN | NOT NULL, DEFAULT TRUE | Признак доступности пункта |

#### 1.3.16. Сущность Warehouse (склад)

Сущность Warehouse предназначена для хранения информации о складах, участвующих в обеспечении заказов товарами.

| Атрибут | Тип данных | Ограничения | Описание |
|---|---|---|---|
| warehouse_id | BIGINT | PK, NOT NULL | Уникальный идентификатор склада |
| name | VARCHAR(150) | NOT NULL | Название склада |
| city | VARCHAR(100) | NOT NULL | Населённый пункт расположения |
| address | VARCHAR(255) | NOT NULL | Адрес склада |
| is_active | BOOLEAN | NOT NULL, DEFAULT TRUE | Признак активности склада |

#### 1.3.17. Сущность ProductStock (остатки товаров)

Сущность ProductStock предназначена для учёта количества товаров, доступных на конкретных складах.

| Атрибут | Тип данных | Ограничения | Описание |
|---|---|---|---|
| warehouse_id | BIGINT | PK, FK, NOT NULL | Идентификатор склада |
| product_id | BIGINT | PK, FK, NOT NULL | Идентификатор товара |
| quantity | INTEGER | NOT NULL, DEFAULT 0 | Общее количество товара |
| reserved_quantity | INTEGER | NOT NULL, DEFAULT 0 | Количество зарезервированного товара |
| updated_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата последнего обновления остатков |

#### 1.3.18. Сущность LoyaltyAccount (бонусный счёт)

Сущность LoyaltyAccount предназначена для хранения информации о бонусном счёте пользователя в программе лояльности.

| Атрибут | Тип данных | Ограничения | Описание |
|---|---|---|---|
| loyalty_account_id | BIGINT | PK, NOT NULL | Уникальный идентификатор бонусного счёта |
| user_id | BIGINT | FK, NOT NULL, UNIQUE | Идентификатор владельца счёта |
| bonus_balance | NUMERIC(10,2) | NOT NULL, DEFAULT 0 | Текущий баланс бонусов |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата создания счёта |
| updated_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата последнего изменения счёта |

#### 1.3.19. Сущность Review (отзыв)

Сущность Review предназначена для хранения оценок и текстовых отзывов пользователей о товарах.

| Атрибут | Тип данных | Ограничения | Описание |
|---|---|---|---|
| review_id | BIGINT | PK, NOT NULL | Уникальный идентификатор отзыва |
| user_id | BIGINT | FK, NOT NULL | Идентификатор автора отзыва |
| product_id | BIGINT | FK, NOT NULL | Идентификатор оцениваемого товара |
| rating | SMALLINT | NOT NULL | Оценка товара |
| text | TEXT | | Текст отзыва |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата публикации отзыва |

#### 1.3.20. Сущность PromoCode (промокод)

Сущность PromoCode предназначена для хранения информации о промокодах и условиях предоставления скидок.

| Атрибут | Тип данных | Ограничения | Описание |
|---|---|---|---|
| promo_code_id | BIGINT | PK, NOT NULL | Уникальный идентификатор промокода |
| code | VARCHAR(50) | NOT NULL, UNIQUE | Текстовое обозначение промокода |
| discount_type | VARCHAR(20) | NOT NULL | Тип скидки |
| discount_value | NUMERIC(10,2) | NOT NULL | Размер скидки |
| valid_from | TIMESTAMP | NOT NULL | Начало действия промокода |
| valid_until | TIMESTAMP | NOT NULL | Окончание действия промокода |
| usage_limit | INTEGER | | Максимальное количество применений |
| is_active | BOOLEAN | NOT NULL, DEFAULT TRUE | Признак активности промокода |

#### 1.3.21. Сущность Notification (уведомление)

Сущность Notification предназначена для хранения уведомлений, направляемых пользователям приложения.

| Атрибут | Тип данных | Ограничения | Описание |
|---|---|---|---|
| notification_id | BIGINT | PK, NOT NULL | Уникальный идентификатор уведомления |
| user_id | BIGINT | FK, NOT NULL | Идентификатор получателя |
| title | VARCHAR(255) | NOT NULL | Заголовок уведомления |
| message | TEXT | NOT NULL | Текст уведомления |
| notification_type | VARCHAR(50) | NOT NULL | Тип уведомления |
| is_read | BOOLEAN | NOT NULL, DEFAULT FALSE | Признак прочтения |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата создания уведомления |

#### 1.3.22. Сущность SupportRequest (обращение в поддержку)

Сущность SupportRequest предназначена для хранения обращений пользователей в службу поддержки приложения и информации об их обработке.

| Атрибут | Тип данных | Ограничения | Описание |
|---|---|---|---|
| support_request_id | BIGINT | PK, NOT NULL | Уникальный идентификатор обращения |
| user_id | BIGINT | FK, NOT NULL | Идентификатор автора обращения |
| subject | VARCHAR(255) | NOT NULL | Тема обращения |
| message | TEXT | NOT NULL | Содержание обращения |
| status | VARCHAR(30) | NOT NULL, DEFAULT 'new' | Статус обработки обращения |
| created_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата создания обращения |
| updated_at | TIMESTAMP | NOT NULL, DEFAULT CURRENT_TIMESTAMP | Дата последнего изменения обращения |

### 1.4. Связи между сущностями

### 1.4. Связи между сущностями

Связи между сущностями определяют взаимосвязи объектов предметной области и обеспечивают целостность данных в разрабатываемой автоматизированной системе «ВкусВилл Mobile». При проектировании модели данных используются связи типа «один к одному» (1:1), «один ко многим» (1:N) и «многие ко многим» (M:N).

**1. Связи типа «один ко многим» (1:N)**

`User — Address`: одному пользователю может соответствовать несколько адресов, при этом каждый адрес принадлежит только одному пользователю. Связь реализуется с помощью внешнего ключа `user_id` в таблице `addresses`.
`User — CustomerOrder`: один пользователь может оформить несколько заказов, каждый заказ связан с одним пользователем. Для реализации связи используется внешний ключ `user_id` в таблице `customer_orders`.
`User — Favorite`: пользователь может добавить в избранное несколько товаров. Каждая запись избранного относится к одному пользователю. Связь реализуется через `user_id` в таблице `favorites`.
`User — ShoppingList`: один пользователь может создавать несколько списков покупок. Каждый список принадлежит одному пользователю. Связь реализуется через `user_id` в таблице `shopping_lists`.
`User — Notification`: одному пользователю может соответствовать несколько уведомлений. Каждое уведомление предназначено одному пользователю. Для связи используется `user_id` в таблице `notifications`.
`User — Review`: пользователь может оставить несколько отзывов на товары, при этом каждый отзыв связан с одним пользователем. Связь реализуется через `user_id` в таблице `reviews`.
`User — SupportRequest`: один пользователь может создать несколько обращений в службу поддержки. Каждое обращение принадлежит одному пользователю. Связь реализуется через `user_id` в таблице `support_requests`.
`Category — Category`: одна категория может содержать несколько вложенных подкатегорий. Каждая подкатегория может иметь одну родительскую категорию. Связь реализуется с помощью `parent_category_id` в таблице `categories`.
`Cart — CartItem`: одна корзина может содержать несколько позиций, каждая из которых относится к одной корзине. Связь реализуется через `cart_id` в таблице `cart_items`
`ShoppingList — ShoppingListItem`: один список покупок может включать несколько позиций, каждая позиция относится к одному списку. Связь реализуется через `shopping_list_id` в таблице `shopping_list_items`.
`CustomerOrder — OrderItem`: один заказ может включать несколько товарных позиций. Каждая позиция относится к одному заказу. Связь реализуется через `order_id` в таблице `order_items`.
`CustomerOrder — Payment`: в рамках одного заказа могут регистрироваться платежи, например при повторной попытке оплаты. Каждый платёж относится к одному заказу. Связь реализуется через `order_id` в таблице `payments`.
`Warehouse — ProductStock`: один склад может содержать сведения об остатках нескольких товаров. Каждая запись об остатке относится к одному складу. Связь реализуется через `warehouse_id` в таблице `product_stock`.
`Product — ProductStock`: для одного товара могут храниться сведения об остатках на нескольких складах. Каждая запись об остатке относится к одному товару. Связь реализуется через `product_id` в таблице `product_stock`.

**2. Связи типа «один к одному» (1:1)**

`User — Cart`: одному пользователю соответствует одна активная корзина, и каждая корзина принадлежит одному пользователю. Связь обеспечивается внешним ключом `user_id` с ограничением `UNIQUE` в таблице `carts`.
`User — LoyaltyAccount`: одному пользователю соответствует одна бонусная учётная запись. Каждая бонусная запись принадлежит одному пользователю. Связь реализуется через `user_id` с ограничением `UNIQUE` в таблице `loyalty_accounts`.
`CustomerOrder — Delivery`: каждому заказу соответствует одна запись о способе получения — доставке или самовывозе. Каждая запись о получении относится к одному заказу. Связь обеспечивается внешним ключом `order_id` с ограничением `UNIQUE` в таблице `deliveries`.

**3. Связи типа «многие ко многим» (M:N)**

`Product — Category`: один товар может относиться к нескольким категориям, а одна категория может включать несколько товаров. Для реализации связи используется промежуточная таблица `product_categories`, содержащая внешние ключи `product_id` и `category_id`.
`Product — Warehouse`: один товар может храниться на нескольких складах, а один склад может содержать множество различных товаров. Связь реализуется через промежуточную таблицу `product_stock`, в которой также хранятся сведения о количестве товара и зарезервированном остатке.

**4. Дополнительные связи**

`CustomerOrder — PromoCode`: один промокод может применяться в нескольких заказах, при этом каждый заказ может быть связан не более чем с одним промокодом. Связь реализуется через внешний ключ `promo_code_id` в таблице `customer_orders`. Использование промокода не является обязательным.
`Product — CartItem`: один товар может присутствовать в позициях разных пользовательских корзин. Каждая позиция корзины ссылается на один товар. Связь реализуется через `product_id` в таблице `cart_items`.
`Product — Favorite`: один товар может быть добавлен в избранное несколькими пользователями. Каждая запись избранного относится к одному товару. Связь реализуется через `product_id` в таблице `favorites`.
`Product — ShoppingListItem`: один товар может входить в несколько списков покупок. Каждая позиция списка ссылается на один товар. Связь реализуется через `product_id` в таблице `shopping_list_items`.
`Product — OrderItem`: один товар может присутствовать в нескольких заказах. Каждая позиция заказа ссылается на один товар. Связь реализуется через `product_id` в таблице `order_items`. Дополнительно в позиции заказа сохраняются название товара и его цена на момент оформления заказа.

Таким образом, разработанная модель данных отражает основные взаимосвязи между пользователями, товарами, заказами и дополнительными функциями приложения. Использование первичных и внешних ключей, а также ограничений уникальности позволяет обеспечить согласованность связанных записей и целостность данных.

### 1.5. SQL-запросы создания таблиц

```sql
CREATE TABLE users (
    user_id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    phone VARCHAR(20) NOT NULL UNIQUE,
    email VARCHAR(255) UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE addresses (
    address_id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(user_id),
    city VARCHAR(100) NOT NULL,
    street VARCHAR(150) NOT NULL,
    house VARCHAR(20) NOT NULL,
    apartment VARCHAR(20),
    entrance VARCHAR(20),
    floor VARCHAR(10),
    comment TEXT,
    is_default BOOLEAN NOT NULL DEFAULT FALSE
);

CREATE TABLE categories (
    category_id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL UNIQUE,
    description TEXT,
    parent_category_id BIGINT REFERENCES categories(category_id),
    is_active BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE products (
    product_id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    manufacturer VARCHAR(255),
    composition TEXT,
    weight VARCHAR(50),
    price NUMERIC(10,2) NOT NULL CHECK (price >= 0),
    image_url TEXT,
    barcode VARCHAR(50) UNIQUE,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE product_categories (
    product_id BIGINT NOT NULL REFERENCES products(product_id),
    category_id BIGINT NOT NULL REFERENCES categories(category_id),
    PRIMARY KEY (product_id, category_id)
);

CREATE TABLE carts (
    cart_id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    user_id BIGINT NOT NULL UNIQUE REFERENCES users(user_id),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE cart_items (
    cart_item_id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    cart_id BIGINT NOT NULL REFERENCES carts(cart_id),
    product_id BIGINT NOT NULL REFERENCES products(product_id),
    quantity INTEGER NOT NULL DEFAULT 1 CHECK (quantity > 0),
    added_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UNIQUE (cart_id, product_id)
);

CREATE TABLE favorites (
    favorite_id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(user_id),
    product_id BIGINT NOT NULL REFERENCES products(product_id),
    added_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UNIQUE (user_id, product_id)
);
CREATE TABLE shopping_lists (
    shopping_list_id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(user_id),
    name VARCHAR(150) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE shopping_list_items (
    shopping_list_item_id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    shopping_list_id BIGINT NOT NULL REFERENCES shopping_lists(shopping_list_id),
    product_id BIGINT NOT NULL REFERENCES products(product_id),
    quantity INTEGER NOT NULL DEFAULT 1 CHECK (quantity > 0),
    is_purchased BOOLEAN NOT NULL DEFAULT FALSE,
    UNIQUE (shopping_list_id, product_id)
);

CREATE TABLE promo_codes (
    promo_code_id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    code VARCHAR(50) NOT NULL UNIQUE,
    discount_type VARCHAR(20) NOT NULL,
    discount_value NUMERIC(10,2) NOT NULL CHECK (discount_value > 0),
    valid_from TIMESTAMP NOT NULL,
    valid_until TIMESTAMP NOT NULL,
    usage_limit INTEGER CHECK (usage_limit IS NULL OR usage_limit > 0),
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    CHECK (valid_until > valid_from)
);

CREATE TABLE customer_orders (
    order_id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(user_id),
    promo_code_id BIGINT REFERENCES promo_codes(promo_code_id),
    order_number VARCHAR(50) NOT NULL UNIQUE,
    status VARCHAR(30) NOT NULL,
    total_amount NUMERIC(10,2) NOT NULL CHECK (total_amount >= 0),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE order_items (
    order_item_id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    order_id BIGINT NOT NULL REFERENCES customer_orders(order_id),
    product_id BIGINT NOT NULL REFERENCES products(product_id),
    product_name VARCHAR(255) NOT NULL,
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    unit_price NUMERIC(10,2) NOT NULL CHECK (unit_price >= 0),
    subtotal NUMERIC(10,2) NOT NULL CHECK (subtotal >= 0)
);

CREATE TABLE payments (
    payment_id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    order_id BIGINT NOT NULL REFERENCES customer_orders(order_id),
    amount NUMERIC(10,2) NOT NULL CHECK (amount >= 0),
    payment_method VARCHAR(50) NOT NULL,
    payment_status VARCHAR(30) NOT NULL,
    transaction_id VARCHAR(255) UNIQUE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    paid_at TIMESTAMP
);

CREATE TABLE pickup_points (
    pickup_point_id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    city VARCHAR(100) NOT NULL,
    street VARCHAR(150) NOT NULL,
    house VARCHAR(20) NOT NULL,
    opening_hours VARCHAR(255),
    is_active BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE deliveries (
    delivery_id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    order_id BIGINT NOT NULL UNIQUE REFERENCES customer_orders(order_id),
    address_id BIGINT REFERENCES addresses(address_id),
    pickup_point_id BIGINT REFERENCES pickup_points(pickup_point_id),
    delivery_type VARCHAR(30) NOT NULL,
    delivery_status VARCHAR(30) NOT NULL,
    delivery_cost NUMERIC(10,2) NOT NULL DEFAULT 0 CHECK (delivery_cost >= 0),
    planned_at TIMESTAMP,
    completed_at TIMESTAMP,
    CHECK (
        (delivery_type = 'delivery'
            AND address_id IS NOT NULL
            AND pickup_point_id IS NULL)
        OR
        (delivery_type = 'pickup'
            AND address_id IS NULL
            AND pickup_point_id IS NOT NULL)
    )
);

CREATE TABLE warehouses (
    warehouse_id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    city VARCHAR(100) NOT NULL,
    address VARCHAR(255) NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE product_stock (
    warehouse_id BIGINT NOT NULL REFERENCES warehouses(warehouse_id),
    product_id BIGINT NOT NULL REFERENCES products(product_id),
    quantity INTEGER NOT NULL DEFAULT 0 CHECK (quantity >= 0),
    reserved_quantity INTEGER NOT NULL DEFAULT 0 CHECK (reserved_quantity >= 0),
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (warehouse_id, product_id),
    CHECK (reserved_quantity <= quantity)
);

CREATE TABLE loyalty_accounts (
    loyalty_account_id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    user_id BIGINT NOT NULL UNIQUE REFERENCES users(user_id),
    bonus_balance NUMERIC(10,2) NOT NULL DEFAULT 0 CHECK (bonus_balance >= 0),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE reviews (
    review_id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(user_id),
    product_id BIGINT NOT NULL REFERENCES products(product_id),
    rating SMALLINT NOT NULL CHECK (rating BETWEEN 1 AND 5),
    text TEXT,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE notifications (
    notification_id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(user_id),
    title VARCHAR(255) NOT NULL,
    message TEXT NOT NULL,
    notification_type VARCHAR(50) NOT NULL,
    is_read BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE support_requests (
    support_request_id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(user_id),
    subject VARCHAR(255) NOT NULL,
    message TEXT NOT NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'new',
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

#### 1.5.1. Пояснение структуры SQL-запросов и ограничений целостности

SQL-запросы разработаны для системы управления базами данных PostgreSQL и предназначены для создания структуры хранения информации автоматизированной системы «ВкусВилл Mobile». В совокупности они формируют реляционную базу данных, включающую 22 взаимосвязанные таблицы.

Таблицы организованы в соответствии с основными функциональными областями приложения:

**Пользователи и адреса:** `users`, `addresses` – хранение учётных записей пользователей и сведений об адресах доставки.
**Каталог товаров:** `products`, `categories`, `product_categories` – хранение информации о товарах, их категориях и связях между ними.
**Покупательские списки:** `carts`, `cart_items`, `favorites`, `shopping_lists`, `shopping_list_items` – обеспечение работы корзины, избранного и пользовательских списков покупок.
**Заказы и оплата:** `customer_orders`, `order_items`, `payments`, `promo_codes` – хранение сведений о заказах, их составе, платежах и применяемых промокодах.
**Доставка и складской учёт:** `deliveries`, `pickup_points`, `warehouses`, `product_stock` – организация доставки, самовывоза и учёта товарных остатков.
**Дополнительные функции:** `loyalty_accounts`, `reviews`, `notifications`, `support_requests` – реализация бонусной программы, отзывов, уведомлений и взаимодействия со службой поддержки.

Для обеспечения целостности и согласованности данных при создании таблиц используются первичные и внешние ключи, а также дополнительные ограничения.

**Первичные и внешние ключи.**

Для каждой таблицы предусмотрен первичный ключ (`PRIMARY KEY`), который обеспечивает уникальную идентификацию каждой записи. В большинстве таблиц в качестве первичного ключа используется отдельное поле с типом `BIGINT`. Для его автоматического формирования применяется конструкция `GENERATED BY DEFAULT AS IDENTITY`.

В таблицах `product_categories` и `product_stock` используются составные первичные ключи, включающие по два поля. Такой подход позволяет однозначно идентифицировать связь между товаром и категорией, а также между товаром и складом.

Внешние ключи (`FOREIGN KEY`), задаваемые с помощью конструкции `REFERENCES`, обеспечивают связи между таблицами и контролируют ссылочную целостность данных. Например, поле `user_id` в таблице `addresses` ссылается на соответствующую запись в таблице `users`. Аналогичным образом реализуются связи между заказами и пользователями, товарами и категориями, корзинами и их содержимым.

**Ограничения целостности данных.**

Для предотвращения некорректного заполнения таблиц используются дополнительные ограничения:
`NOT NULL` – запрещает отсутствие значения в обязательных полях. Применяется, например, для наименований товаров, номеров телефонов и дат создания записей.
`UNIQUE` – обеспечивает уникальность значений в заданных полях. Используется для номеров телефонов, адресов электронной почты, штрихкодов товаров и номеров заказов. Также применяется для предотвращения повторного добавления одного товара в корзину или избранное пользователя.
`DEFAULT` – задаёт значение поля по умолчанию, если при добавлении записи оно не указано. Например, для дат создания используется `CURRENT_TIMESTAMP`, а для логических полей устанавливаются значения `TRUE` или `FALSE`.
`CHECK` – обеспечивает проверку соответствия значения заданному условию. Например, количество товара не может быть отрицательным, стоимость заказа должна быть неотрицательной, а рейтинг отзыва должен находиться в диапазоне от 1 до 5.

Дополнительно используются ограничения для проверки согласованности связанных данных. В частности, в таблице `deliveries` предусмотрена проверка соответствия способа получения заказа указанному адресу или пункту самовывоза. В таблице `product_stock` контролируется, чтобы количество зарезервированного товара не превышало общего количества товара на складе.

Таким образом, разработанная структура базы данных обеспечивает хранение и взаимосвязь основных данных, необходимых для функционирования автоматизированной системы «ВкусВилл Mobile». Использование реляционной модели, первичных и внешних ключей, а также ограничений целостности позволяет уменьшить вероятность появления дублирующихся и некорректных записей. Предложенная структура может служить основой для дальнейшей разработки серверной части приложения и реализации взаимодействия между его функциональными компонентами.
## 2. Схема сервисов приложения
### 2.1. Архитектурная схема

Для проектирования серверной части автоматизированной системы «ВкусВилл Mobile» предлагается использовать микросервисную архитектуру. В рамках данного подхода приложение разделяется на несколько функционально независимых сервисов, каждый из которых отвечает за определённую область бизнес-логики.

Взаимодействие мобильного и веб-клиента с серверной частью осуществляется через единый API Gateway. Он принимает входящие запросы, выполняет их маршрутизацию к соответствующим сервисам и возвращает клиентам результаты обработки.

Каждый сервис реализует собственную функциональность и взаимодействует с другими компонентами системы посредством программных интерфейсов. Для хранения данных предполагается использование реляционной СУБД PostgreSQL.

```mermaid
flowchart TB
    subgraph CLIENTS["Клиентский уровень"]
        MOBILE["Мобильное приложение"]
        WEB["Веб-приложение"]
    end

    subgraph GATEWAY["Уровень доступа"]
        API["API Gateway"]
    end

    subgraph SERVICES["Уровень бизнес-логики"]
        AUTH["Сервис авторизации"]
        CATALOG["Сервис каталога"]
        CART["Сервис корзины"]
        ORDER["Сервис заказов"]
        PAYMENT["Сервис оплаты"]
        DELIVERY["Сервис доставки"]
        LOYALTY["Сервис лояльности"]
        SUPPORT["Сервис поддержки"]
        NOTIFY["Сервис уведомлений"]
    end

    subgraph DATA["Уровень хранения данных"]
        DB_AUTH[("БД пользователей")]
        DB_CATALOG[("БД каталога")]
        DB_CART[("БД корзин")]
        DB_ORDER[("БД заказов")]
        DB_PAYMENT[("БД платежей")]
        DB_DELIVERY[("БД доставки")]
        DB_LOYALTY[("БД бонусов")]
        DB_SUPPORT[("БД обращений")]
        DB_NOTIFY[("БД уведомлений")]
    end

    subgraph EXTERNAL["Внешние системы"]
        BANK["Платёжный шлюз банка"]
        PUSH["Сервис push-уведомлений"]
    end

    MOBILE --> API
    WEB --> API

    API --> AUTH
    API --> CATALOG
    API --> CART
    API --> ORDER
    API --> PAYMENT
    API --> DELIVERY
    API --> LOYALTY
    API --> SUPPORT

    AUTH --> DB_AUTH
    CATALOG --> DB_CATALOG
    CART --> DB_CART
    ORDER --> DB_ORDER
    PAYMENT --> DB_PAYMENT
    DELIVERY --> DB_DELIVERY
    LOYALTY --> DB_LOYALTY
    SUPPORT --> DB_SUPPORT
    NOTIFY --> DB_NOTIFY

    ORDER --> PAYMENT
    ORDER --> DELIVERY
    ORDER --> LOYALTY
    PAYMENT --> BANK
    NOTIFY --> PUSH
    ORDER --> NOTIFY
    DELIVERY --> NOTIFY
```
### 2.2. Назначение сервисов

В предлагаемой архитектуре выделяются следующие основные сервисы:

1. **Сервис авторизации (Auth Service).** Отвечает за регистрацию пользователей, проверку учётных данных, авторизацию и управление пользовательскими сессиями. Обеспечивает разграничение доступа к функциям приложения.
    
2. **Сервис каталога (Catalog Service).** Обеспечивает получение и обработку информации о товарах и категориях. Предоставляет сведения о наименованиях, составе, стоимости, характеристиках и доступности товаров.
    
3. **Сервис корзины (Cart Service).** Отвечает за управление пользовательскими корзинами: добавление и удаление товаров, изменение их количества и получение текущего состава корзины.
    
4. **Сервис заказов (Order Service).** Обеспечивает оформление заказов, формирование их состава, расчёт итоговой стоимости и управление статусами выполнения заказа.
    
5. **Сервис оплаты (Payment Service).** Отвечает за обработку платёжных операций, взаимодействие с внешним платёжным шлюзом и сохранение информации о результатах оплаты.
    
6. **Сервис доставки (Delivery Service).** Обеспечивает выбор способа получения заказа, работу с адресами доставки и пунктами самовывоза, а также отслеживание состояния доставки.
    
7. **Сервис лояльности (Loyalty Service).** Предназначен для управления бонусными счетами пользователей, начисления и списания бонусов, а также применения условий программы лояльности.
    
8. **Сервис поддержки (Support Service).** Обеспечивает создание и обработку обращений пользователей, хранение истории запросов и контроль их статусов.
    
9. **Сервис уведомлений (Notification Service).** Отвечает за формирование и отправку уведомлений о событиях приложения, включая изменение статуса заказа, результаты оплаты и состояние доставки. Для передачи push-уведомлений используется внешний сервис уведомлений.
    
Каждый сервис реализует отдельную функциональную область системы. Такое разделение позволяет изменять и развивать отдельные компоненты независимо друг от друга, а также упрощает сопровождение серверной части приложения.
### 2.3. Протоколы взаимодействия

Для обмена данными между компонентами автоматизированной системы «ВкусВилл Mobile» предлагается использовать следующие протоколы и форматы взаимодействия:

1. **HTTPS (HyperText Transfer Protocol Secure).** Используется для защищённого обмена данными между клиентскими приложениями и API Gateway. Применение HTTPS обеспечивает шифрование передаваемой информации и защиту от её перехвата при передаче по сети.
    
2. **REST (Representational State Transfer).** Используется в качестве архитектурного стиля для организации взаимодействия между клиентскими приложениями и серверными сервисами. Для выполнения операций применяются HTTP-методы GET, POST, PUT, PATCH и DELETE.
    
3. **JSON (JavaScript Object Notation).** Используется в качестве формата представления данных при обмене запросами и ответами между компонентами системы. Данный формат позволяет передавать структурированную информацию о пользователях, товарах, корзинах и заказах.
    
4. **Внутреннее взаимодействие сервисов по HTTP/HTTPS.** Применяется для передачи запросов между микросервисами. Например, сервис заказов обращается к сервису оплаты для создания платёжной операции, а сервис доставки получает сведения о заказе для организации его выполнения.
    
5. **Интеграция с внешними системами.** Для взаимодействия с платёжным шлюзом и сервисом push-уведомлений используются предоставляемые ими программные интерфейсы. Обмен данными осуществляется по защищённым HTTP-соединениям.
    
Таким образом, основным способом взаимодействия компонентов системы является обмен HTTP-запросами и ответами с использованием REST-подхода и формата JSON. Применение HTTPS обеспечивает защиту передаваемых данных, а единый API Gateway упрощает организацию доступа к серверным функциям приложения.

### 2.4. API-контракты

API-контракты определяют правила взаимодействия клиентских приложений с серверными сервисами. Они описывают доступные конечные точки (endpoints), используемые HTTP-методы, параметры запросов, структуру передаваемых данных и форматы ответов.

В рамках проектируемой системы API-контракты разрабатываются для трёх основных функциональных сервисов: авторизации, каталога товаров и корзины. Все запросы передаются в формате JSON по протоколу HTTPS. Для единообразия адреса конечных точек используют версионирование `/api/v1/`.

#### 2.4.1. Сервис авторизации

**Назначение:** выполнение входа пользователя в систему.
**Конечная точка:** `POST /api/v1/auth/login`
**Тело запроса:**
```
{
  "phone": "+79991234567",
  "password": "user_password"
}
```

**Успешный ответ (HTTP 200 OK):**
```
{
  "user_id": 125,
  "access_token": "example_access_token",
  "token_type": "Bearer"
}
```

**Возможные ошибки:**
- `400 Bad Request` – некорректный формат запроса.
    
- `401 Unauthorized` – неверные учётные данные.
    
- `500 Internal Server Error` – внутренняя ошибка сервера.

В результате успешной авторизации клиент получает идентификатор пользователя и токен доступа, который используется при выполнении последующих запросов к защищённым функциям приложения.
#### 2.4.2. Сервис каталога

**Назначение:** получение списка товаров и информации о конкретном товаре.
**Конечная точка:** `GET /api/v1/products`
**Параметры запроса:**

- `category_id` — идентификатор категории (необязательный параметр);
    
- `search` — поисковая строка для поиска товара по наименованию (необязательный параметр);
    
- `page` — номер страницы результатов;
    
- `limit` — количество товаров на одной странице.

**Пример запроса:**
```
GET /api/v1/products?category_id=5&page=1&limit=20
```
**Успешный ответ (HTTP 200 OK):**

```
{
  "products": [
    {
      "product_id": 101,
      "name": "Молоко 3,2%",
      "price": 89.90,
      "weight": "930 мл",
      "image_url": "https://example.com/images/milk.jpg",
      "is_active": true
    },
    {
      "product_id": 102,
      "name": "Кефир 2,5%",
      "price": 79.90,
      "weight": "900 мл",
      "image_url": "https://example.com/images/kefir.jpg",
      "is_active": true
    }
  ],
  "page": 1,
  "limit": 20,
  "total": 2
}
```

**Возможные ошибки:**

- `400 Bad Request` – некорректные параметры запроса.
    
- `404 Not Found` – указанная категория не найдена.
    
- `500 Internal Server Error` – внутренняя ошибка сервера.

Сервис каталога возвращает клиентскому приложению сведения о товарах с учётом заданных параметров поиска и фильтрации. Полученные данные используются для отображения каталога и предоставления пользователю возможности выбора товаров.
#### 2.4.3. Сервис корзины

**Назначение:** добавление товара в корзину пользователя и изменение её содержимого.  
**Конечная точка:** `POST /api/v1/cart/items`  
**Тело запроса:**

```
{
  "product_id": 101,
  "quantity": 2
}
```

**Успешный ответ (HTTP 201 Created):**

```
{
  "cart_id": 25,
  "items": [
    {
      "product_id": 101,
      "name": "Молоко 3,2%",
      "quantity": 2,
      "unit_price": 89.90,
      "subtotal": 179.80
    }
  ],
  "total_amount": 179.80
}
```

**Возможные ошибки:**

- `400 Bad Request` – некорректный формат запроса или количество товара.
    
- `401 Unauthorized` – пользователь не авторизован.
    
- `404 Not Found` – товар не найден.
    
- `409 Conflict` – товар недоступен для добавления в корзину.
    
- `500 Internal Server Error` – внутренняя ошибка сервера.  

Сервис корзины обрабатывает запрос на добавление товара, проверяет его наличие в каталоге и сохраняет сведения о товаре и его количестве. После успешного выполнения операции клиент получает обновлённое содержимое корзины и её итоговую стоимость.

## 3. Основные запросы и взаимодействие сервисов

В данном разделе рассматриваются основные сценарии работы автоматизированной системы «ВкусВилл Mobile». Для каждого сценария с помощью диаграмм последовательности отображается порядок взаимодействия пользователя, клиентского приложения, API Gateway и серверных сервисов.

Диаграммы отражают последовательность передачи запросов, обработку данных, обращение к базам данных и получение результатов. Рассматриваемые сценарии являются частью предлагаемой архитектуры системы.
### 3.1. Регистрация и авторизация

Регистрация позволяет создать новую учётную запись в системе. Пользователь вводит необходимые данные в мобильном приложении, после чего запрос передаётся через API Gateway в сервис авторизации. Сервис проверяет уникальность номера телефона, сохраняет данные нового пользователя в базе данных и возвращает результат регистрации.

```mermaid
sequenceDiagram
    actor U as Пользователь
    participant C as Мобильное приложение
    participant G as API Gateway
    participant A as Сервис авторизации
    participant D as БД пользователей

    U->>C: Ввод номера телефона и пароля
    C->>G: POST /api/v1/auth/register
    G->>A: Передача запроса регистрации
    A->>D: Проверка уникальности номера телефона
    D-->>A: Результат проверки

    alt Номер телефона свободен
        A->>A: Хеширование пароля
        A->>D: Сохранение учётной записи
        D-->>A: Подтверждение создания пользователя
        A-->>G: user_id и результат регистрации
        G-->>C: HTTP 201 Created
        C-->>U: Уведомление об успешной регистрации
    else Номер телефона уже зарегистрирован
        A-->>G: Ошибка регистрации
        G-->>C: HTTP 409 Conflict
        C-->>U: Уведомление о существующей учётной записи
    end
```

**Авторизация пользователя**

Авторизация предназначена для проверки учётных данных зарегистрированного пользователя и предоставления ему доступа к функциям системы. Пользователь вводит номер телефона и пароль. Сервис авторизации проверяет наличие учётной записи и соответствие введённого пароля сохранённому хешу. При успешной проверке формируется токен доступа, который используется для подтверждения полномочий пользователя при последующих запросах.


```mermaid
sequenceDiagram
    actor U as Пользователь
    participant C as Мобильное приложение
    participant G as API Gateway
    participant A as Сервис авторизации
    participant D as БД пользователей

    U->>C: Ввод номера телефона и пароля
    C->>G: POST /api/v1/auth/login
    G->>A: Передача запроса авторизации
    A->>D: Поиск пользователя по номеру телефона
    D-->>A: Данные пользователя и хеш пароля

    alt Учётные данные корректны
        A->>A: Проверка пароля
        A->>A: Формирование токена доступа
        A-->>G: user_id и access_token
        G-->>C: HTTP 200 OK
        C-->>U: Отображение главного экрана
    else Учётные данные некорректны
        A-->>G: Ошибка авторизации
        G-->>C: HTTP 401 Unauthorized
        C-->>U: Сообщение об ошибке авторизации
    end
```

Таким образом, регистрация и авторизация обеспечивают создание учётных записей и контролируемый доступ пользователей к системе. При регистрации сервис проверяет уникальность номера телефона и сохраняет данные пользователя, а при авторизации проверяет введённые учётные данные и формирует токен доступа. Использование API Gateway обеспечивает единый способ взаимодействия клиентского приложения с сервисом авторизации.
### 3.2. Поиск и просмотр товара

Данный сценарий позволяет пользователю находить товары в каталоге и просматривать подробную информацию о выбранной позиции. Пользователь вводит поисковый запрос или выбирает категорию товаров. Мобильное приложение передаёт запрос через API Gateway в сервис каталога, который выполняет поиск в базе данных и возвращает подходящие товары. При выборе конкретного товара приложение запрашивает его подробную информацию.

```mermaid
sequenceDiagram
    actor U as Пользователь
    participant C as Мобильное приложение
    participant G as API Gateway
    participant S as Сервис каталога
    participant D as БД каталога

    U->>C: Ввод поискового запроса
    C->>G: GET /api/v1/products?search=молоко
    G->>S: Передача запроса поиска
    S->>D: Поиск товаров по названию
    D-->>S: Список найденных товаров
    S-->>G: Результаты поиска
    G-->>C: HTTP 200 OK и список товаров
    C-->>U: Отображение результатов поиска

    U->>C: Выбор товара
    C->>G: GET /api/v1/products/{product_id}
    G->>S: Запрос информации о товаре
    S->>D: Получение данных о товаре
    D-->>S: Название, описание, цена и другие сведения
    S-->>G: Подробная информация о товаре
    G-->>C: HTTP 200 OK
    C-->>U: Отображение карточки товара
```

В результате выполнения данного сценария пользователь получает список товаров, соответствующих поисковому запросу, и может перейти к просмотру подробной информации о выбранном товаре. Сервис каталога выполняет обработку запросов и получает необходимые сведения из базы данных. API Gateway обеспечивает маршрутизацию запросов между мобильным приложением и сервисом каталога.
### 3.3. Добавление товара в корзину

Данный сценарий позволяет пользователю добавлять выбранные товары в корзину и изменять их количество. Мобильное приложение передаёт запрос через API Gateway в сервис корзины. Сервис проверяет наличие товара в каталоге, сохраняет информацию о выбранной позиции и её количестве в базе данных корзин, после чего рассчитывает общую стоимость содержимого корзины и возвращает обновлённые данные.

```mermaid
sequenceDiagram
    actor U as Пользователь
    participant C as Мобильное приложение
    participant G as API Gateway
    participant S as Сервис корзины
    participant CAT as Сервис каталога
    participant D as БД корзин

    U->>C: Выбор товара и количества
    C->>G: POST /api/v1/cart/items
    G->>S: Передача запроса добавления товара
    S->>CAT: Проверка наличия товара
    CAT-->>S: Данные о товаре

    alt Товар существует и доступен
        S->>D: Проверка наличия товара в корзине
        D-->>S: Результат проверки
        S->>D: Добавление товара или изменение количества
        D-->>S: Подтверждение сохранения
        S->>D: Получение содержимого корзины
        D-->>S: Список товаров и их количество
        S->>S: Расчёт общей стоимости
        S-->>G: Обновлённые данные корзины
        G-->>C: HTTP 201 Created
        C-->>U: Отображение обновлённой корзины
    else Товар недоступен
        S-->>G: Ошибка добавления товара
        G-->>C: HTTP 409 Conflict
        C-->>U: Сообщение о недоступности товара
    end
```

В ходе выполнения сценария сервис корзины получает запрос на добавление товара и обращается к сервису каталога для проверки существования и доступности выбранной позиции. После успешной проверки информация о товаре сохраняется в базе данных корзин. Если товар уже присутствует в корзине, его количество обновляется. Затем сервис рассчитывает общую стоимость товаров и возвращает клиентскому приложению обновлённое содержимое корзины.
### 3.4. Оформление и оплата заказа

Данный сценарий охватывает процесс оформления заказа, выбора способа получения товаров и проведения оплаты. Пользователь подтверждает состав корзины, указывает адрес доставки или выбирает пункт самовывоза. Мобильное приложение передаёт запрос через API Gateway в сервис заказов. Сервис проверяет данные заказа, рассчитывает итоговую стоимость и создаёт запись о заказе. Затем сервис оплаты взаимодействует с внешним платёжным шлюзом для проведения платежа. После получения результата оплаты обновляется статус заказа, а пользователь получает уведомление о результате операции.

```mermaid
sequenceDiagram
    actor U as Пользователь
    participant C as Мобильное приложение
    participant G as API Gateway
    participant O as Сервис заказов
    participant DC as Сервис доставки
    participant P as Сервис оплаты
    participant B as Платёжный шлюз банка
    participant DO as БД заказов
    participant DP as БД платежей
    participant N as Сервис уведомлений

    U->>C: Подтверждение корзины и выбор способа получения
    C->>G: POST /api/v1/orders
    G->>O: Передача данных заказа
    O->>DC: Проверка параметров доставки или самовывоза
    DC-->>O: Подтверждение возможности получения заказа
    O->>D: Сохранение заказа
    D-->>O: Подтверждение создания заказа
    O->>P: Запрос на проведение оплаты
    P->>B: Передача платёжных данных
    B-->>P: Результат обработки платежа

    alt Оплата прошла успешно
        P->>D: Обновление статуса оплаты
        D-->>P: Подтверждение обновления
        P-->>O: Подтверждение оплаты
        O->>D: Обновление статуса заказа
        D-->>O: Подтверждение обновления
        O->>N: Передача события об оформлении заказа
        N-->>O: Подтверждение принятия события
        O-->>G: Данные оформленного заказа
        G-->>C: HTTP 201 Created
        C-->>U: Уведомление об успешном оформлении
    else Оплата не прошла
        P-->>O: Информация об ошибке оплаты
        O->>D: Изменение статуса заказа
        D-->>O: Подтверждение обновления
        O-->>G: Информация о неуспешной оплате
        G-->>C: Ответ с ошибкой оплаты
        C-->>U: Уведомление о необходимости повторной оплаты
    end
```
В рамках данного сценария сервис заказов получает данные о содержимом корзины и выбранном способе получения товаров, проверяет возможность выполнения заказа и сохраняет его в базе данных. После создания заказа сервис оплаты направляет запрос во внешний платёжный шлюз банка. Полученный результат оплаты обрабатывается сервисом оплаты, после чего сервис заказов обновляет статус заказа. Сервис уведомлений передаёт пользователю информацию об успешном оформлении или необходимости повторной оплаты.

Таким образом, взаимодействие нескольких сервисов обеспечивает выполнение полного цикла оформления заказа: от подтверждения его состава до получения результата оплаты и информирования пользователя.
## 4. Mind-map приложения

В данном разделе представляется функциональная структура автоматизированной системы «ВкусВилл Mobile» в виде дерева функций. Она отражает основные возможности приложения, их группировку по функциональным направлениям и взаимосвязи между отдельными элементами. Также рассматривается доступность функций в мобильной и веб-версиях системы.

### 4.1. Дерево функций
```mermaid
flowchart TD
    A["ВкусВилл Mobile"]

    A --> B["Регистрация и авторизация"]
    A --> C["Каталог товаров"]
    A --> D["Корзина и списки"]
    A --> E["Заказы"]
    A --> F["Доставка и самовывоз"]
    A --> G["Программа лояльности"]
    A --> H["Личный кабинет"]
    A --> I["Поддержка"]

    B --> B1["Регистрация"]
    B --> B2["Вход в систему"]
    B --> B3["Выход из системы"]

    C --> C1["Просмотр категорий"]
    C --> C2["Поиск товаров"]
    C --> C3["Просмотр карточки товара"]
    C --> C4["Просмотр отзывов"]

    D --> D1["Добавление товара в корзину"]
    D --> D2["Изменение количества товаров"]
    D --> D3["Избранное"]
    D --> D4["Списки покупок"]

    E --> E1["Оформление заказа"]
    E --> E2["Оплата заказа"]
    E --> E3["Просмотр истории заказов"]
    E --> E4["Отслеживание статуса заказа"]

    F --> F1["Выбор адреса доставки"]
    F --> F2["Выбор пункта самовывоза"]
    F --> F3["Просмотр статуса доставки"]

    G --> G1["Просмотр бонусного баланса"]
    G --> G2["Начисление бонусов"]
    G --> G3["Использование бонусов"]

    H --> H1["Редактирование профиля"]
    H --> H2["Управление адресами"]
    H --> H3["Уведомления"]

    I --> I1["Создание обращения"]
    I --> I2["Просмотр обращений"]
```

### 4.2. Описание основных узлов
Функциональная структура приложения включает следующие основные направления:

- **Регистрация и авторизация** – создание учётной записи, вход пользователя в систему и завершение сеанса.
    
- **Каталог товаров** – просмотр категорий, поиск товаров, получение информации о составе, характеристиках, стоимости и отзывах.
    
- **Корзина и списки** – добавление товаров в корзину, изменение их количества, формирование списка избранного и пользовательских списков покупок.
    
- **Заказы** – оформление и оплата заказов, просмотр истории покупок и отслеживание текущего статуса заказа.
    
- **Доставка и самовывоз** – выбор способа получения товаров, управление адресами доставки и выбор пункта самовывоза.
    
- **Программа лояльности** – просмотр бонусного баланса, получение и использование бонусов.
    
- **Личный кабинет** – управление персональными данными, адресами и настройками уведомлений.
    
- **Поддержка** – создание обращений в службу поддержки и просмотр информации об их обработке.

### 4.3. Кроссплатформенность

Предлагаемая система предусматривает использование двух типов клиентских приложений: мобильного и веб-приложения. Оба варианта взаимодействуют с общей серверной частью через API Gateway, однако набор доступных функций может различаться в зависимости от особенностей пользовательского интерфейса и назначения платформы.

Мобильное приложение предназначено для полноценного использования системы в повседневных условиях. Веб-приложение обеспечивает доступ к основным функциям через браузер.

Предполагаемое распределение функциональности между клиентскими приложениями представлено в таблице.

| Функция                        | Мобильное приложение | Веб-приложение |
| :----------------------------- | :------------------: | :------------: |
| Регистрация и авторизация      |          Да          |       Да       |
| Просмотр каталога товаров      |          Да          |       Да       |
| Поиск товаров                  |          Да          |       Да       |
| Просмотр карточки товара       |          Да          |       Да       |
| Добавление товаров в корзину   |          Да          |       Да       |
| Избранное и списки покупок     |          Да          |       Да       |
| Оформление заказа              |          Да          |       Да       |
| Оплата заказа                  |          Да          |       Да       |
| Просмотр истории заказов       |          Да          |       Да       |
| Отслеживание статуса заказа    |          Да          |       Да       |
| Выбор адреса доставки          |          Да          |       Да       |
| Выбор пункта самовывоза        |          Да          |       Да       |
| Управление бонусным балансом   |          Да          |       Да       |
| Управление профилем и адресами |          Да          |       Да       |
| Push-уведомления               |          Да          |      Нет       |
| Создание обращения в поддержку |          Да          |       Да       |
Таким образом, мобильное и веб-приложение используют общую серверную инфраструктуру и обеспечивают доступ к основным функциям системы. При этом мобильная версия дополнительно предполагает использование push-уведомлений, позволяющих оперативно информировать пользователя об изменениях статуса заказа и других событиях. Разделение клиентских приложений позволяет учитывать особенности различных платформ без дублирования серверной бизнес-логики.