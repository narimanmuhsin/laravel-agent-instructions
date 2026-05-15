# Notifications & Mailables

Notification channels, Mailable classes, queuing, and localization.

Loaded when sending emails, SMS, push, database, or broadcast notifications. Called from `agent-instructions.md` routing table.

---

## Notifications

Use Laravel **Notifications** when the same message should reach a user via **multiple channels** (mail, database, broadcast, sms).

- Place in `app/Notifications/`.
- Naming: past-tense or noun (`OrderShipped`, `LowBalanceWarning`).
- Implement `ShouldQueue` for I/O channels.
- Define **`via()`** to declare channels per notifiable (or per user preference).
- One Notification class per business event.

```php
final class OrderShipped extends Notification implements ShouldQueue
{
    use Queueable;

    public function __construct(public readonly Order $order) {}

    /** @return array<int, string> */
    public function via(User $notifiable): array
    {
        return ['mail', 'database', 'broadcast'];
    }

    public function toMail(User $notifiable): MailMessage
    {
        return (new MailMessage)
            ->subject(__('mail.order_shipped.subject', ['number' => $this->order->number]))
            ->markdown('emails.order-shipped', ['order' => $this->order]);
    }

    /** @return array<string, mixed> */
    public function toArray(User $notifiable): array
    {
        return [
            'order_id' => $this->order->id,
            'order_number' => $this->order->number,
        ];
    }

    public function toBroadcast(User $notifiable): BroadcastMessage
    {
        return new BroadcastMessage($this->toArray($notifiable));
    }
}
```

Send:

```php
$user->notify(new OrderShipped($order));
Notification::send($users, new OrderShipped($order));
```

---

## Mailables

Use **Mailable** when you only need email (no other channels) and need fine-grained mail-specific control.

- Place in `app/Mail/`.
- Naming: noun or past-tense (`WelcomeMail`, `InvoicePaidMail`).
- Implement `ShouldQueue` for any non-trivial send.
- Prefer **Markdown** templates for transactional emails (consistent layout, dark-mode friendly).
- Use **Blade** components for marketing emails needing custom design.
- Build subject/from via `Envelope`, content via `Content`, attachments via `attachments()`.

```php
final class InvoicePaidMail extends Mailable implements ShouldQueue
{
    use Queueable, SerializesModels;

    public function __construct(public readonly Invoice $invoice) {}

    public function envelope(): Envelope
    {
        return new Envelope(
            subject: __('mail.invoice_paid.subject', ['number' => $this->invoice->number]),
        );
    }

    public function content(): Content
    {
        return new Content(
            markdown: 'emails.invoice-paid',
            with: ['invoice' => $this->invoice],
        );
    }

    /** @return array<int, Attachment> */
    public function attachments(): array
    {
        return [
            Attachment::fromStorageDisk('s3', $this->invoice->pdf_path)
                ->as("invoice-{$this->invoice->number}.pdf")
                ->withMime('application/pdf'),
        ];
    }
}
```

Send:

```php
Mail::to($invoice->user)->send(new InvoicePaidMail($invoice));
```

---

## Notification vs Mailable — Decision

| Need | Use |
|---|---|
| Send to multiple channels (mail + db + push) | **Notification** |
| User can pick which channels to receive | **Notification** + per-user preference |
| Email only, no in-app inbox | **Mailable** |
| Marketing email with rich layout | **Mailable** + Blade components |
| Transactional event ("OrderShipped") | **Notification** |
| Always queue for delivery | Both implement `ShouldQueue` |

---

## Templates

- Markdown templates in `resources/views/emails/` or `resources/views/vendor/mail/`.
- Use **Sentence case** for subjects and CTAs.
- Plain text alternative auto-generated from Markdown — no manual `text` view needed.
- For Blade: place in `resources/views/emails/{section}/` and use components for shared layout.

---

## Localization

- Always wrap user-facing strings in `__()` / `trans()`.
- Subject lines, body text, button labels — all localized.
- Use `$notification->locale($user->locale)` to send in the user's preferred locale.
- Translation files: `lang/{locale}/mail.php`, `lang/{locale}/notifications.php`.
- See `localization.md` for naming conventions.

```php
$user->notify((new OrderShipped($order))->locale($user->locale));
```

---

## Database Notifications

Use the `database` channel for in-app notification feeds.

- Migration: `php artisan notifications:table`.
- Mark read: `$notification->markAsRead()`.
- Query unread: `$user->unreadNotifications`.

Keep `toArray()` payload minimal — store IDs, not full models. Resolve at display time.

---

## Broadcasting

Use the `broadcast` channel for real-time UI updates.

- Configure broadcaster in `config/broadcasting.php` (Pusher, Reverb, Ably).
- Authorize private channels in `routes/channels.php`.
- Keep broadcast payloads small; clients fetch details via API if needed.

---

## Anti-Patterns

- ❌ Inline `Mail::raw(...)` — use a proper Mailable.
- ❌ Synchronous send in HTTP request — always queue.
- ❌ Hardcoded subject/body strings — localize with `__()`.
- ❌ Embedding user PII in subject lines.
- ❌ One giant Notification trying to be both transactional and marketing.
- ❌ Sending notifications inside a DB transaction — defer until after commit (use `DB::afterCommit()`).
- ❌ Logging the full notification payload (may contain PII).
- ❌ Forgetting the `database` migration when adding the `database` channel.
