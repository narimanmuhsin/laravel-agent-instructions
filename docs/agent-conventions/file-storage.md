# File Storage

Storage facade, disk conventions, signed URLs, uploads.

Loaded when handling files, uploads, or attachments. Called from `agent-instructions.md` routing table.

---

## Disk Conventions

Configure disks in `config/filesystems.php`. Standard set:

| Disk | Use |
|---|---|
| `local` | Server-private files (logs, temp, internal artifacts) |
| `public` | Public assets served directly (avatars, images) |
| `s3` (or `r2`, `spaces`) | User-uploaded files, large attachments, backups |
| `temp` | Short-lived intermediate files |

Access via `Storage::disk('s3')`.

---

## Uploads

- Validate **MIME type**, **extension**, **size** in the Form Request.
- Sanitize filenames — never trust user-supplied names.
- Store with a generated name (UUID / ULID) + safe extension.
- Save the **original filename** in a separate DB column when needed.

```php
public function rules(): array
{
    return [
        'file' => ['required', 'file', 'mimes:pdf,jpg,png', 'max:5120'], // 5MB
    ];
}
```

```php
final readonly class StoreAttachmentAction
{
    public function execute(UploadedFile $file, User $user): Attachment
    {
        $extension = $file->getClientOriginalExtension();
        $path = $file->storeAs(
            path: "attachments/{$user->id}",
            name: Str::ulid() . ".{$extension}",
            options: 's3',
        );

        return Attachment::create([
            'user_id' => $user->id,
            'disk' => 's3',
            'path' => $path,
            'original_name' => $file->getClientOriginalName(),
            'mime_type' => $file->getMimeType(),
            'size' => $file->getSize(),
        ]);
    }
}
```

---

## Signed / Temporary URLs

Never expose private files directly. Generate **time-limited signed URLs**:

```php
$url = Storage::disk('s3')->temporaryUrl(
    $attachment->path,
    now()->addMinutes(15),
);
```

Default TTL: **15 minutes** for downloads, **5 minutes** for previews.

---

## Streaming Downloads

For large files:

```php
return Storage::disk('s3')->download($attachment->path, $attachment->original_name);
```

For controlled streaming with headers:

```php
return response()->streamDownload(
    callback: fn () => echo Storage::disk('s3')->get($attachment->path),
    name: $attachment->original_name,
    headers: ['Content-Type' => $attachment->mime_type],
);
```

---

## Temp Files

Use the `temp` disk for ephemeral processing. Clean up explicitly or via a scheduled command.

```php
$tempPath = Storage::disk('temp')->put('imports', $file);

try {
    $this->importAction->execute($tempPath);
} finally {
    Storage::disk('temp')->delete($tempPath);
}
```

---

## Image / Media Processing

Use **spatie/laravel-medialibrary** for image/file attachments tied to models — it handles conversions, responsive images, and cleanup.

For ad-hoc processing, use `intervention/image` and process in a **queued Job**, not synchronously.

---

## Lifecycle Management

- Delete files when the parent record is deleted — use an **Observer** on the parent model:

```php
final class AttachmentObserver
{
    public function deleted(Attachment $attachment): void
    {
        Storage::disk($attachment->disk)->delete($attachment->path);
    }
}
```

- Periodically prune **orphaned files** via a scheduled command.

---

## Anti-Patterns

- ❌ Storing raw user-supplied filenames on the filesystem.
- ❌ Returning direct public URLs for sensitive files — use signed URLs.
- ❌ Loading entire file contents into memory (`file_get_contents`) for large files.
- ❌ Synchronous image processing in HTTP request — queue it.
- ❌ Hardcoded disk names in business logic — use config.
- ❌ Forgetting to delete files when the parent record is deleted.
- ❌ Using `local` disk for user uploads on multi-server deployments.
