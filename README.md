# Football Pitch Booking System (n8n + Telegram + Google Sheets)

A booking system for a club with two pitches. Customers book through a **Telegram bot** or a **web page**, both using the same Google Sheet, so a slot booked in one place is unavailable in the other.

## Business rules
| Rule | Value |
|---|---|
| Pitches | 2 (`field_1`, `field_2`) |
| Price | 150 EGP per hour |
| Hours | 07:00 to 04:00 the next day (Africa/Cairo) |
| Durations | 1 or 2 hours |
| Booking window | 7 days |
| Limit | 3 upcoming bookings per phone number |
| Cancellation | Free 3 hours or more before the start, otherwise a 20% fee |

## Workflows
| Workflow | Trigger | Job |
|---|---|---|
| Telegram booking bot | Telegram message or button | Customer and admin interface |
| Web booking API | 6 webhooks | Backend for the booking page |
| Scheduled tasks | Every 10 minutes | Completes past bookings, sends reminders |
| Daily report (currently inactive) | Daily, 09:00 | Admin summary and session cleanup |
| Error alerts | Error Trigger | Notifies the admin of failures |

```mermaid
flowchart LR
    C([Customer]) --> T[Telegram bot]
    C --> W[Web page] --> A[Web booking API]
    T --> S[(Google Sheet: Bookings)]
    A --> S
    S --> J[Scheduled tasks]
    S --> R[Daily report]
    J -- Reminder --> C
    R --> M([Admin])
    T -- Notifications --> M
    A -- Notifications --> M
```

## 1. Telegram booking bot
```mermaid
flowchart TD
    A([Message or button]) --> B[Load session and parse]
    B --> R{Action}
    R --> M[Main menu]
    R --> N[Book a pitch]
    R --> V[Available times]
    R --> L[My bookings, modify, cancel]
    R --> Q[Free-text request]
    R --> D[Admin commands]
    N --> P[Pitch, day, time, duration]
    P --> I[Customer sends name and phone]
    I --> K{Slot still free?}
    K -- No --> X([Conflict message])
    K -- Yes --> S[Save to sheet]
    S --> Z{Won over simultaneous bookings?}
    Z -- No --> X
    Z -- Yes --> O([Confirmation to customer and admin])
    Q --> P
```

- **Booking:** choose pitch, day, time and duration, then send name and Egyptian mobile number in one message.
- **Free text:** understands Arabic requests such as `عايز أحجز الأحد الساعة 10`.
- **Sessions:** choices are kept in an n8n Data Table; typed confirmation is accepted within 30 minutes.
- **Modify:** the old booking is cancelled only after the new one is confirmed.
- **Cancel:** shows the fee and asks for confirmation.
- **Failures:** the customer gets a temporary-error message and the admin gets the details.

### Admin commands
| Command | Effect |
|---|---|
| `/today`, `/tomorrow` | List bookings and total value |
| `/day YYYY-MM-DD` | List a specific day |
| `/block 1 YYYY-MM-DD 18-20` | Block a pitch (maintenance or phone booking) |
| `/cancel ID` | Cancel a booking or remove a block |

## 2. Web booking API
| Endpoint | Method | Purpose |
|---|---|---|
| `/webhook/club-availability` | GET | Free slots and prices |
| `/webhook/club-book` | POST | Create a booking |
| `/webhook/club-find` | POST | Find bookings by name and phone |
| `/webhook/club-lookup` | POST | Booking details by ID and phone |
| `/webhook/club-modify` | POST | Change pitch, day, time or duration |
| `/webhook/club-cancel` | POST | Cancel a booking |

```mermaid
flowchart TD
    A([Request from web page]) --> G{Rate limit and duplicate check}
    G -- Blocked --> X([Rejection])
    G -- Allowed --> R[Read the sheet]
    R --> V{Valid and available?}
    V -- No --> X
    V -- Yes --> W[Write change]
    W --> C{Conflict after re-reading?}
    C -- Yes --> U([Undo and reject])
    C -- No --> O([Success and admin notification])
```

The diagram shows booking and modification. Read requests only return data, and cancellation skips the conflict re-check.

**Protection:** limits per IP, phone and booking ID; a `requestId` prevents repeated submissions; a hidden `website` field traps simple bots; availability is cached for 10 seconds.

## 3. Scheduled tasks
```mermaid
flowchart TD
    A([Every 10 minutes]) --> B[Read all bookings]
    B --> C[Find finished bookings] --> D[Mark Completed]
    B --> E[Find bookings starting within 2 hours] --> F[Send Telegram reminder] --> G[Mark reminder sent]
```
Reminders go out about 2 hours and 1 hour before the start, to customers who booked through Telegram.

## 4. Daily report
```mermaid
flowchart TD
    A([Every day 09:00]) --> B[Read bookings] --> C[Build report] --> D([Send to admin])
    A --> E[Set cutoff: 1 day ago] --> F[Delete old sessions]
```
The report covers yesterday's bookings, cancellations and revenue, plus the counts for today and tomorrow.

## 5. Error alerts
```mermaid
flowchart LR
    A([Bot, web API or scheduled task fails]) --> B[Error Trigger] --> C([Telegram alert to admin])
```
The alert includes the workflow name, node, error text and execution ID.

## Data
Sheet tab `Bookings`, with these columns:

`رقم الحجز` `كود الملعب` `الملعب` `اسم العميل` `رقم التليفون` `التاريخ` `وقت البداية` `وقت النهاية` `المدة بالدقائق` `السعر` `حالة الدفع` `حالة الحجز` `انتهاء الحجز المؤقت` `مرجع الدفع` `معرف تليجرام` `تم إرسال التذكير`

Statuses: `Confirmed`, `Pending`, `Cancelled`, `Completed`.

## Setup
1. Create the Google Sheet with the columns above.
2. Create the n8n Data Table used for sessions.
3. Create the customer bot and the admin bot with [@BotFather](https://t.me/BotFather).
4. Import the workflows and attach Google Sheets and Telegram credentials.
5. Replace the `YOUR_...` placeholders.
6. Set the error alerts workflow as the **Error Workflow** of the others.
7. Point the booking page to your webhook URLs, and activate the workflows.

Never commit real tokens, chat IDs, sheet IDs or customer data.
