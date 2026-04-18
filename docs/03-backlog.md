# Backlog

## Context

Product: online table reservation system  
Domain: restaurant table booking  
Service: `table_reservation`  
Capacity rule: up to 3 online bookings per one `timeslot`  
NFR focus: a11y-first  

The backlog describes the main user needs for the MVP. User stories use the same roles and terms as Vision & Scope: `customer`, `restaurant_staff`, `restaurant_manager`, `timeslot`, `booking`, `capacity`, `booking_status`.

---

## User Stories

### US-01 — search_available_timeslots

Як `customer` хочу переглядати доступні `timeslots` для `table_reservation`, щоб швидко обрати зручний час для бронювання.

### US-02 — create_booking

Як `customer` хочу створити `booking`, вказавши `customer_name`, `customer_email`, `customer_phone` і `timeslot_id`, щоб зарезервувати столик у доступний час.

### US-03 — prevent_overbooking

Як `customer` хочу отримати зрозумілу помилку, якщо `timeslot` уже заповнений, щоб не створити недійсне або дубльоване бронювання.

### US-04 — view_booking_result

Як `customer` хочу бачити результат створення `booking`, щоб розуміти, чи моє бронювання прийняте системою.

### US-05 — manage_timeslots

Як `restaurant_manager` хочу створювати та оновлювати `timeslots`, щоб керувати online-доступністю ресторану.

### US-06 — view_booking_overview

Як `restaurant_manager` хочу бачити огляд `bookings`, щоб контролювати online-бронювання та завантаженість слотів.

### US-07 — view_daily_booking_list

Як `restaurant_staff` хочу бачити `daily_booking_list`, щоб підготуватися до обслуговування гостей у конкретний день.

### US-08 — cancel_booking

Як `restaurant_manager` хочу скасувати `booking`, щоб звільнити `timeslot` і підтримувати актуальний стан розкладу.

### US-09 — send_booking_notification

Як `customer` хочу отримати повідомлення про результат `booking`, щоб мати підтвердження створення або зміни бронювання.

---

## Acceptance Criteria

### US-01 — search_available_timeslots

#### AC-01.1 — successful availability search

Given `customer` обрав `service = table_reservation` і діапазон дат  
When `customer` надсилає `availability_query`  
Then система повертає список `available_timeslots`  
And кожен `timeslot` має `start_at` і `end_at` у форматі ISO 8601 UTC  

#### AC-01.2 — no available timeslots

Given для обраного діапазону немає доступних `timeslots`  
When `customer` надсилає `availability_query`  
Then система повертає порожній список `available_timeslots`  
And `customer` бачить зрозумілий стан `empty_state`  

#### AC-01.3 — invalid date range

Given `customer` вказав некоректний діапазон дат  
When `customer` надсилає `availability_query`  
Then система повертає помилку з кодом `invalid_format`  
And система не повертає `available_timeslots` для некоректного запиту  

---

### US-02 — create_booking

#### AC-02.1 — successful booking creation

Given існує активний `timeslot` і кількість active `bookings` у ньому менша за `capacity`  
When `customer` надсилає `booking_request` з валідними `customer_name`, `customer_email`, `customer_phone` і `timeslot_id`  
Then система створює `booking` зі `status = requested`  
And система повертає `booking_id` і код відповіді `201`  

#### AC-02.2 — unavailable timeslot

Given у `timeslot` уже є 3 active `bookings`  
When `customer` надсилає `booking_request` для цього `timeslot_id`  
Then система не створює `booking`  
And система повертає помилку з кодом `slot_unavailable`  

#### AC-02.3 — invalid customer data

Given `customer_email` або `customer_phone` мають некоректний формат  
When `customer` надсилає `booking_request`  
Then система не створює `booking`  
And система повертає помилку з кодом `invalid_format`  

---

### US-08 — cancel_booking

#### AC-08.1 — successful booking cancellation

Given існує `booking` зі `status = requested`  
When `restaurant_manager` змінює `booking_status` на `cancelled`  
Then система оновлює `booking_status` на `cancelled`  
And `cancelled_at` заповнюється у форматі ISO 8601 UTC  

#### AC-08.2 — booking not found

Given `booking_id` не існує  
When `restaurant_manager` намагається скасувати `booking`  
Then система не змінює жодні дані  
And система повертає помилку з кодом `reference_not_found`  

#### AC-08.3 — invalid status transition

Given `booking` уже має `status = cancelled`  
When `restaurant_manager` повторно намагається скасувати `booking`  
Then система не змінює `booking_status`  
And система повертає помилку з кодом `state_transition_not_allowed`  