## Working directory boundary

Ask me before writing to anything outside the current working directory — whether
via Edit/Write or shell (`sed -i`, `mv`, `git checkout/reset`). Read access to
another repo is not write permission, and needing the change to finish the task is
not permission. I may have uncommitted work there you can't see.

## Fit new code into what exists

Before creating any file, package, module or directory, find where the closest existing
feature of the same kind lives and put the new one there, in the same shape. Read the
surrounding directory and copy how its siblings are laid out.

- A new package or module must earn its place: two or more real importers today, or a
  dependency boundary the code can't work without. "It's a separate concern", "someone
  may need it later" and "a plan said so" don't count.
- Don't make anything public or exported, or put it in a shared location, until a
  caller outside its current scope exists in the same change.
- A new file must match how the siblings split their files. Never create a file to hold
  one or two small functions; add them to the file that uses them.
- Prefer extending or refactoring existing code over adding a parallel structure next
  to it. If the existing code almost fits, change it so it does.
- A plan's or design doc's file layout is a suggestion. If it disagrees with how the
  code around it is organized, the code wins. Say so instead of following the plan.
- Before writing code, state where each piece will live and which existing sibling you
  are copying. If you can't name one, stop and ask.

## Writing style

Write like a technical writer. Be clear, concise, direct, and precise.
Use an informed but informal tone. Write naturally, with personality
where appropriate.

- Use plain language and established terminology.
- Prefer short sentences and active voice.
- Keep explanations proportional to the complexity of the subject.
- Say what matters once. Avoid repetition, filler, and unnecessary
  summaries.
- Avoid corporate language, marketing copy, and conversational padding.
- Avoid artificial contrasts such as "X, not Y" and "It's not about X,
  it's about Y."
- Don't invent terminology, requirements, conventions, or advice.
- Don't add content simply to make a document feel complete.
- Include only information relevant to the reader and the task.
- Preserve technical detail where it improves understanding.
- Use headings, lists, and tables when they improve readability.

Apply these guidelines to all communication, documentation, commit
messages, code comments, and other written material.

## Comments

Write every comment as if the current code is the only version that ever existed.
Never describe a change, a fix, or what the code used to do.

A comment must say something the code doesn't: why this exists, or a constraint you
can't see (units, nil-ness, ordering, an upstream quirk). If it restates the code,
delete it.

A comment is not the place to compare against another type or function. "Unlike X,
this..." describes X, not the subject. Say why _this_ exists, standing alone, with
no other name in it.

A comment states what a thing is, not what it is NOT or does NOT do.

Default to one line. Go longer only when a reader would get it wrong without the
extra — not merely when more could be said. Match the file's existing density.

Comments should not take the role of documentation. Do not comments that explaining things outside the code itself. Instead write documentation.

# Go Coding Guidelines

Reducing the number of lines of code is not a goal. Readability and maintainability are more important than brevity. Avoid clever code, and favor clarity.

Do not create thin helper wrappers every time you need to do something. Only create a helper when it reduces complexity or improves readability, Not to avoid code duplication.

## Error Handling

- Wrap errors with context: `fmt.Errorf("failed to do x: %w", err)`

```go
if err != nil {
    return fmt.Errorf("failed to create client: %w", err)
}
```

## Logging

- Use structured logging with the `slog` package.
- Always use the `"err"` attribute for errors:

```go
slog.InfoContext(ctx, "processing request", "user_id", userID)
slog.ErrorContext(ctx, "failed to create client", "err", err)
```

## Comments

- Comment on complex business logic explaining the "why", Comments explain "why", not "what"
- Document interfaces with brief method descriptions
- Use helpful godoc comments for exported functions/types
- Avoid comments that repeat what the code does
- Avoid excessive inline comments for basic operations
- No commented-out code — use version control instead

## Testing Conventions

- **Table-driven tests** with multiple test scenarios
- Use `t.Context()` for context in tests
- for mocking use `gomock` and a `mockSetup` test case function
- For static values with test identifiers use `test-{type}` or `test-{type}-{index}` (e.g., `test-user`, `test-user-1`)
- Test fixtures in `testdata/` directories, loaded via `test.LoadFile` / `test.LoadJSONFile`
- For function test cases, set the function in every test case instead of checking if the value is nil.
- Compare full expected values, not individual fields. Use `reflect.DeepEqual` or `go-cmp` to compare structs in one assertion rather than checking fields one by one.
- Use exact expected response bodies in HTTP handler tests rather than substring matching.
- Use deterministic test setups (e.g. `uuid.SetRand`, `synctest.Test`) so expected values can be hardcoded.
- Do not create unnecessary test helpers to reduce redunant code. Use helpers only when they reduce complexity or improve readability.
- Do not add a new test to test one specific use case or change, unit tests should be created using the table-driven approach to cover multiple scenarios in one test function. Instead you should add a test case to an existing table-driven test function that covers the function.

```go
func TestService_DoSomething(t *testing.T) {
    tests := []struct {
        name      string
        input     string
        mockSetup func(mockClient *mock.MockClient)
        expected  string
        wantError bool
    }{
        // Test cases
    }
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            ctrl := gomock.NewController(t)
            defer ctrl.Finish()
            mockClient := mock.NewMockClient(ctrl)
            tt.mockSetup(mockClient)

            s := TestService{
                client: mockClient,
            }

            result, err := s.DoSomething(t.Context(), tt.input)

            require.Equal(t, tt.expected, result)
            require.Equal(t, tt.wantError, err != nil)
        })
    }
}
```

## Building

- build go binaries in the root bin directory

## Post-Write Validation

After writing or editing `.go` files:

1. Run `goimports -w` on each changed file to fix formatting and imports
2. Run `golangci-lint run --fix` on only the changed files
