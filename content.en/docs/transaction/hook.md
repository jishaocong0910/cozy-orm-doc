---
title: Transaction Hooks
weight: 3
---

# Transaction Hooks

Transaction hooks let you run a callback before a transaction commits or after it completes.

Call `hook, ok := db.TxHook(ctx)` to register a hook. The call returns a hook and `true` when the context carries an active transaction for `db` and registration is still open. Otherwise it returns `nil, false`.

## Hook Callbacks

Use the following methods on the returned hook to choose when a callback runs.

### BeforeCommit

Use `BeforeCommit(handler func(ctx context.Context) error)` to run work immediately before commit.

The handler receives the context passed to `TxHook`, so its database operations can participate in the same transaction. If the handler returns an error, the transaction rolls back and `Do` returns that error.

*Example*

```go
type ImportFileTask struct {
	FileUrl     *string
	ContentType *string
}

// ImportFile schedules a file import or runs it immediately.
func ImportFile(ctx context.Context, fileUrl string) error {
	// In a transaction, enqueue the import for later processing.
	if h, ok := db.TxHook(ctx); ok {
		// hookCtx is the registration context. This insert uses the same transaction.
		h.BeforeCommit(func(hookCtx context.Context) error {
			contentType, _ := ctx.Value("Content-Type").(string)
			_, err := db.Insert[ImportFileTask](hookCtx).Entities(&ImportFileTask{
				FileUrl:     new(fileUrl),
				ContentType: new(contentType),
			}).Do()
			return err
		})
	} else {
		// Outside a transaction, import the file immediately.
		doImportFile(ctx, fileUrl)
	}
	return nil
}
```

### AfterComplete

Use `AfterComplete(handler func(ctx context.Context, commit bool), copyCtxKeys ...any)` to run work after a successful commit or rollback.

The handler receives a fresh context derived from `context.Background()`. The `commit` argument is `true` after a successful commit and `false` after a successful rollback.

If the handler panics, CozyORM recovers the panic and logs an error. The transaction outcome and the error returned by `Do` are unaffected.

Pass keys in `copyCtxKeys` to copy their values from the registration context into the handler's context.

```go
// ImportFile defers the import until commit when called in a transaction.
func ImportFile(ctx context.Context, fileUrl string) error {
	// Import the file only if the transaction commits.
	if h, ok := db.TxHook(ctx); ok {
		// hookCtx carries the selected values but no transaction.
		h.AfterComplete(func(hookCtx context.Context, commit bool) {
			if commit {
				doImportFile(hookCtx, fileUrl)
			}
		}, "Content-Type") // Copy the Content-Type value into hookCtx.
	} else {
		// Outside a transaction, import the file immediately.
		doImportFile(ctx, fileUrl)
	}
	return nil
}
```

## Registration Limits

Register hooks in the transaction callback. Registration has already closed when `BeforeCommit` runs, and the context passed to `AfterComplete` carries no transaction. Calling `db.TxHook` with either handler's context returns `nil, false`.

*Example*

```go
func main() {
	db.Tx(nil).Do(func(ctx context.Context) error {
		registerHook1(ctx)
		return nil
	})
}

func registerHook1(ctx context.Context) {
	h, ok := db.TxHook(ctx)
	fmt.Println(ok) // true

	// Registration has closed, so neither callback can register another hook.
	h.BeforeCommit(func(ctx context.Context) error {
		registerHook2(ctx)
		registerHook3(ctx)
		return nil
	})
}

func registerHook2(ctx context.Context) {
	_, ok := db.TxHook(ctx)
	fmt.Println(ok) // false
}

func registerHook3(ctx context.Context) {
	_, ok := db.TxHook(ctx)
	fmt.Println(ok) // false
}
```
