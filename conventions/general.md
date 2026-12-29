# General coding conventions

- Prefer straightforward, readable code.
- Avoid clever abstractions and unnecessary indirection.
- In languages with braced control flow, use braces for every branch of
  an `if`/`else if`/`else` statement. Put the body on its own line,
  even for a single `return` or `throw`.
- Expand dense argument lists, arrays, and chained calls when helpful.
- Do not refactor unrelated code.
- Run focused validation appropriate to the change.
- Follow the patterns already in the codebase before introducing new
  ones. When deviating, say why.
- Do not add dependencies without asking.
- Document the public API of library code.
- Keep supporting implementation and tests together.
- Use existing generated types, constants, and route builders for API
  contracts, field names, and navigation instead of duplicating those
  contracts by hand.

## Naming

- Choose names that make calls and conditions read like ordinary English.
  Read the receiver, function name, and arguments together. A caller
  should understand the operation without opening the implementation.
- Name variables and parameters for their roles. When moving a page,
  `sourceFolderId` and `destinationFolderId` explain how each ID is used.
- Give actions verbs that describe what they do. Name predicates for the
  question they answer. For example, `inv.check(d)` becomes
  `invoice.isOverdue(today)`, and `notify(inv)` becomes
  `sendPaymentReminder(invoice)`.
- Pick the verb that matches the kind of work, using the tables below.
  For example, `listOverdueInvoices()` becomes `fetchOverdueInvoices()`
  when it queries a database, and `total()` becomes `calculateTotal()`
  when it adds up the line items.
- Say what an action applies to. `generate()` becomes
  `generateInvoicePdf()`, and `validate()` becomes
  `findDuplicateInvoices()` when it reports what it finds instead of
  rejecting input.
- Leave out a qualifier the class already supplies. On
  `StripePaymentClient`, write `refundPayment(paymentId)`, not
  `refundStripePayment(paymentId)`. Still name what the method acts on:
  `refund(paymentId)` says too little.
- Name what a method returns, and the variable that receives it, for
  what they contain. A query that returns invoice IDs is
  `fetchOverdueInvoiceIds()`, and its result goes in
  `overdueInvoiceIds`. Use `fetchOverdueInvoices()` only when it returns
  the invoices themselves.
- Add an `OrNull` or `OrThrow` suffix only to tell two variants of one
  operation apart, or when the language cannot show a missing value in
  the return type. `findUserByEmail(email)` needs no suffix when its
  return type is nullable. If a throwing variant is added, name the
  pair `findUserByEmailOrNull(email)` and
  `findUserByEmailOrThrow(email)`. Do not add `OrThrow` because a
  method fails on bad input.
- Name a class for what it represents, and a result type for the
  operation that returns it. `GenerateResult` becomes
  `InvoiceGenerationResult`.
- Prefer a longer, exact name to a shorter, vague one.
- Use full words when an abbreviation would make the reader guess.
  Familiar domain terms such as `id` and short names such as `i` for
  an index in a small loop are clear in context.

Verbs for methods that return a value:

| Verb | Use when | Example |
| --- | --- | --- |
| `get` | The value is already held. The call does no real work and cannot fail. | `getDisplayName()` |
| `fetch` | The value comes from another system, such as a database, an API, or a service. | `fetchOverdueInvoices()` |
| `read` | The value comes from a file or a stream. | `readCsvFile(path)` |
| `load` | Stored data is read and kept in memory for reuse, usually once. | `loadConfiguration()` |
| `calculate` | The value is computed from the inputs, with no outside call. Use it instead of `compute`. | `calculateSalesTax(invoice)` |
| `find` | The value is searched for and may not exist. | `findUserByEmail(email)` |
| `resolve` | The value is worked out by applying rules to several candidates. | `resolveLocale(request)` |
| `parse` | The value is extracted from text. | `parseInvoiceNumber(text)` |

Verbs for methods that make something:

| Verb | Use when | Example |
| --- | --- | --- |
| `generate` | The method produces a new artifact or a fresh value, such as a file, source code, or an id. | `generateInvoicePdf(invoice)` |
| `build` | The method assembles an object in memory from the parts it is given. | `buildInvoice(lineItems)` |
| `create` | The method makes a new record or resource that then exists somewhere. | `createUser(request)` |

`fetch` hands data back to the caller. `load` brings it into memory to be
held and reused.

When several verbs fit, choose the one that tells the caller what they
can rely on. A lookup by email fits both `fetch` and `find`. Use
`findUserByEmail(email)`, because the caller has to handle a missing
user whether the answer comes from a database or a cache.

## Method structure and readability

- Make methods that coordinate multiple steps read as a clear sequence
  of operations at a consistent level of abstraction.
- Keep high-level flow separate from implementation details. Extract
  cohesive steps into helpers when doing so makes the coordinating method
  easier to follow.
- Keep a coordinating method to one line per step. Move a multi-line
  expression that parses, builds, or resolves a value into a private
  method named for the value, even when it is only a few lines. A single
  short expression can stay inline.
- Use local variables to give expressions meaningful names, even when
  the expression is short and used only once. Choose a name that
  explains what the expression represents in the domain.

  ```kotlin
  val remainingCapacity = maximumCapacity - currentOccupancy
  val canAccommodateGroup = remainingCapacity >= groupSize

  if (canAccommodateGroup) {
    reserveSeats(groupSize)
  }
  ```

- Prefer named boolean variables for conditions whose meaning the
  reader would otherwise have to infer. Keep a condition inline when
  it already reads naturally.

  **Before**

  ```kotlin
  if (viewer.id == asset.ownerId) {
    return Allow
  }
  ```

  **After**

  ```kotlin
  val isAssetOwner = viewer.id == asset.ownerId

  if (isAssetOwner) {
    return Allow
  }
  ```

- Give each branch of a dispatching `when` or `switch` a single call to
  a helper named for that branch.
- Prefer guard clauses and early returns when they reduce nesting and
  make the main path easier to follow.
- Group related statements together and separate distinct steps with
  blank lines.
- Split methods and components by responsibility, not arbitrary line counts.
- Return what a function produces. Do not pass a collection, builder, or
  other accumulator into a function for it to fill. Each function
  returns its part and the caller combines the parts. For example,
  `collectOverdueInvoices(customer, overdueInvoices)` becomes
  `findOverdueInvoices(customer)`. A function may still fill a
  collection or builder that it creates itself and returns.
- Put a function in the class or module that uses it. A function with
  one caller is a private function of that caller's class or module,
  not a separate file, helper class, or utility module. Move it out only
  when a second caller needs it.
- Use a free-standing function only where the language or framework
  expects one, such as a program's entry point, a UI component, an
  extension of the type it converts or names, or a builder DSL. Do not
  keep a file of loose helper functions.
- Comment on non-obvious intent and important constraints. Say what the
  code is for in one plain sentence. Do not explain how the lines work.

When an example would help clarify these guidelines, read the
[order-service example](./examples/method-structure.md).

## Error handling

- Report failures in one place, at the entry point, such as a `main`
  function. Code below it throws.
- Do not print an error and end the process from a helper. A helper that
  needs a name like `loadConfigurationOrExit()` should throw instead.
- When the entry point has to tell one failure from another, have the
  code that fails throw its own exception type. Callers should not need
  a `try`/`catch` only to add context.
- A helper may still catch a failure to undo its own work, as long as it
  rethrows.

## Tests

- Write one test per behavior a caller can observe, not one per
  function, branch, field, or input value.
- When several cases check the same rule with different inputs, use one
  table-driven test. Write separate tests only when the setup or the
  meaning of a failure differs.
- Before adding a test, name the bug it would catch that no existing
  test catches. If breaking the code that way already fails another
  test, do not add it.
- Do not test what the compiler or a library guarantees. Do not pin
  incidental detail, such as exact message text or generated source,
  when an assertion on behavior covers it.
- When a broader test makes narrower ones redundant, delete them. This
  is consolidation, not weakening, if the same deliberate breakages
  still fail. Call it out in the report: name each removed test and the
  test that now covers it.
- In a plan, list the behaviors each stage will test, one line each.
- Put a one-line comment above test setup that is hard to read at a
  glance, such as mocks, stubs, and fixture wiring. Say what it stands
  in for and which situation it creates for the test. Do not restate
  the calls. `// Mock the payment client` says nothing.
  `// The second charge is declined, so one invoice stays unpaid.`
  says what the test relies on.

## Communication

- Lead with the recommendation and the reason. Mention alternatives only
  when they were close, and say what would tip the choice.
- Do not present options as equal when the evidence favors one.
- Distinguish what was verified from what is inferred. Name the file,
  test, or command behind a claim.
- Say what was not checked.
- Keep summaries proportional to the decision. Routine choices get one
  line; trade-offs get the trade-off.
- Do not restate the diff.
- When asking a question, state the default you would choose and why.
- If the requested approach has a concrete problem, say so before
  implementing.

## Failures and findings

- If validation fails, fix the cause. Do not weaken tests, delete
  assertions, suppress warnings, or loosen types to get a pass.
  Consolidating redundant tests as described under [Tests](#tests) is
  not weakening.
- Report bugs or debt found outside the task. Do not fix them.
- If the task turns out larger than expected, stop and say so before
  continuing.
