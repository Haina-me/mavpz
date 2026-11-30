# Генерація PlantUML activity для US-2-3 (Оформлення замовлення)

**Мій запит:**
> У файлі spec_activity моя готова специфікація процесу оформлення замовлення US-2-3:
Переведи цю специфікацію в код PlantUML Activity, суворо дотримуючись моїх рішень:
Розділи кроки за доріжками ролей (swimlanes): Користувач, Frontend, Backend, БД, Bank (Шлюз).
У КП1 реалізуй паралельне завантаження даних (getCartItems, getActiveAddresses, getActivePaymentMethods) через fork/fork again/end fork.
Реалізуй два розгалуження if/else: валідація форми на Frontend (КП2) та обробка відповіді банку на Backend (200 OK, 403 Payment Declined, 504 Gateway Timeout).
Для повідомлення processPayment до Bank (Шлюз) та отримання відповіді/таймауту використай UML-фігури сигналів (> та <).
У гілці 200 OK додай цикл while для insertOrderItem, як у моїй Sequence-діаграмі.

**Результат від AI:**

@startuml
title Процес оформлення замовлення з кошика (US-2-3)

|Користувач|
start
:Натискає «Оформити замовлення»;

|Frontend|
:Надсилає getCheckoutData(customer_id);

|Backend|
:Ініціює паралельне завантаження даних;

|БД|
fork
  :getCartItems(customer_id);
fork again
  :getActiveAddresses(customer_id);
fork again
  :getActivePaymentMethods(customer_id);
end fork

|Backend|
:Агрегує дані та повертає 200 OK;

|Frontend|
:Відображає сторінку оформлення;

|Користувач|
:Обирає адресу та спосіб оплати
(або залишає поля порожніми);
:Натискає «Підтвердити замовлення»;

|Frontend|
if (Обрано і адресу, і спосіб оплати?) then (ні)
  :Показує повідомлення про необхідність обрати дані;
  note right: Оплата не ініціюється (КП2)
  stop
else (так)
  :Надсилає checkout(customer_id, address_id, payment_method_id);
endif

|Backend|
:Надсилає processPayment(amount, bank_token)>

|Bank (Шлюз)|
:Отримує processPayment<
:Обробляє платіжну транзакцію;

|Backend|
if (Яка відповідь від Bank (Шлюз)?) then (200 OK)
  :Отримує 200 OK (transaction_id)<

  |БД|
  :insertOrder(customer_id, address_id, total_amount);
  while (Є ще товари в кошику?) is (так)
    :insertOrderItem(order_id, product_id, quantity, price);
  endwhile (ні)
  :recordPayment(order_id, payment_method_id, transaction_id);
  :deleteCartItems(customer_id);

  |Backend|
  :Повертає 200 OK (Order Created);

  |Frontend|
  :Показує сторінку успішного оформлення;
  stop

elseif (403 Payment Declined) then (відмова)
  :Отримує 403 Payment Declined<
  :Замовлення не створюється, кошик зберігається;
  :Повертає 402 Payment Required;

  |Frontend|
  :Показує повідомлення про відмову в оплаті;
  stop

else (Немає відповіді / Таймаут)
  :Спрацьовує таймер очікування<
  :Замовлення не створюється, кошик зберігається;
  :Повертає 504 Gateway Timeout;

  |Frontend|
  :Показує повідомлення про таймаут
  (сервіс оплати тимчасово недоступний);
  stop
endif

@enduml

[**Діаграма**](./docs/activity_diagram_R1.svg) 