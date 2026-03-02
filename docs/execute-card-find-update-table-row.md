# How do I use an Execute Code card to find and update a table row?

## TL;DR

In an Execute Code card, use the table's built-in helper methods to find a row by filter, then update it by its `id`:

```javascript
// Find the row
const rows = await UsersTable.findRecords({
  filter: { email: { $eq: workflow.userEmail } },
  limit: 1,
})

if (rows.length > 0) {
  // Update it by record ID
  await UsersTable.updateRecord(rows[0].id, {
    lastLogin: new Date().toISOString(),
    loginCount: rows[0].loginCount + 1,
  })
}
```

## Two APIs Available in Execute Code

Inside an Execute Code card, you have access to **two** ways to interact with tables:

### 1. Table Helper Methods (simpler)

Each table in your bot is available as a global object named after the table (e.g., `UsersTable`, `Data1Table`). These provide a simplified API:

```javascript
// Find records
const rows = await MyTable.findRecords({ filter: { ... }, limit: 10, offset: 0 })

// Update a single record by ID
await MyTable.updateRecord(recordId, { fieldName: 'newValue' })

// Get a single record by ID
const record = await MyTable.getRecord(recordId)

// Create a record
await MyTable.createRecord({ field1: 'value1', field2: 'value2' })

// Delete a record by ID
await MyTable.deleteRecord(recordId)
```

### 2. Botpress Client (more control)

The `client` object gives you the full Botpress Client API with more options (pagination metadata, warnings, errors):

```javascript
// Find with full response
const { rows, count, limit, offset } = await client.findTableRows({
  table: 'UsersTable',
  filter: { email: { $eq: workflow.userEmail } },
  limit: 1,
  offset: 0,
})

// Update (requires row `id` in the row object)
await client.updateTableRows({
  table: 'UsersTable',
  rows: [{ id: rows[0].id, lastLogin: new Date().toISOString() }],
})
```

## Complete Example: Find and Update

Here's a real-world pattern — look up a user by email and update their profile:

```javascript
// Step 1: Find the row using a filter
const rows = await UsersTable.findRecords({
  filter: { email: { $eq: workflow.userEmail } },
  limit: 1,
})

// Step 2: Check if the row exists
if (rows.length === 0) {
  workflow.updateResult = 'User not found'
} else {
  const user = rows[0]

  // Step 3: Update the row by its ID
  await UsersTable.updateRecord(user.id, {
    name: workflow.newName,
    updatedAt: new Date().toISOString(),
  })

  workflow.updateResult = 'User updated successfully'
}
```

## Filter Syntax

Filters use a MongoDB-like syntax. Common operators:

| Operator   | Description                | Example                                |
| ---------- | -------------------------- | -------------------------------------- |
| `$eq`      | Equal to                   | `{ status: { $eq: 'active' } }`       |
| `$ne`      | Not equal to               | `{ status: { $ne: 'deleted' } }`      |
| `$gt`      | Greater than               | `{ age: { $gt: 18 } }`                |
| `$gte`     | Greater than or equal      | `{ age: { $gte: 18 } }`               |
| `$lt`      | Less than                  | `{ price: { $lt: 100 } }`             |
| `$lte`     | Less than or equal         | `{ price: { $lte: 100 } }`            |
| `$in`      | Matches any in array       | `{ role: { $in: ['admin', 'mod'] } }` |
| `$nin`     | Matches none in array      | `{ role: { $nin: ['banned'] } }`       |
| `$exists`  | Field exists               | `{ phone: { $exists: true } }`        |
| `$regex`   | Pattern match              | `{ name: { $regex: '^John' } }`       |

### Combining filters with logical operators

```javascript
// AND — all conditions must match
const rows = await UsersTable.findRecords({
  filter: {
    $and: [
      { status: { $eq: 'active' } },
      { age: { $gte: 18 } },
    ],
  },
})

// OR — any condition matches
const rows = await UsersTable.findRecords({
  filter: {
    $or: [
      { role: { $eq: 'admin' } },
      { role: { $eq: 'moderator' } },
    ],
  },
})
```

### AI-powered filters

You can also use natural language with the `AI` template tag:

```javascript
const rows = await UsersTable.findRecords({
  filter: AI`users who signed up this month and are from ${workflow.country}`,
  limit: 10,
})
```

## Alternative: Use an Upsert Instead

If you want to update a row if it exists **or** create it if it doesn't, use `upsertRecords` with a key column:

```javascript
await UsersTable.upsertRecords('email', [
  {
    email: workflow.userEmail,
    name: workflow.userName,
    lastLogin: new Date().toISOString(),
  },
])
```

Or via the client:

```javascript
await client.upsertTableRows({
  table: 'UsersTable',
  keyColumn: 'email',
  rows: [
    {
      email: workflow.userEmail,
      name: workflow.userName,
      lastLogin: new Date().toISOString(),
    },
  ],
})
```

## Why Use Execute Code Instead of Table Cards?

The Studio has built-in **Table Cards** (Find Records, Update Record, etc.) that work without code. Use an **Execute Code card** when you need to:

- **Combine find + update in one step** — Table Cards can't chain operations; you'd need a Find Records card, then a separate Update Record card in the next node
- **Add conditional logic** — e.g., only update if a certain condition is met
- **Transform data** before updating — e.g., increment a counter, merge objects
- **Handle errors** with try/catch

## Available Libraries

Execute Code cards come with these pre-imported libraries:

- **[Axios](https://axios-http.com/)** — HTTP requests
- **[Lodash](https://lodash.com/)** (as `_`) — utility functions
- **[Luxon](https://moment.github.io/luxon/)** (as `luxon`) — date/time handling

## Sources

- [Execute Code Card docs](https://botpress.com/docs/studio/concepts/cards/execute-code)
- [Tables concept docs](https://botpress.com/docs/studio/concepts/tables)
- [Table Cards docs](https://botpress.com/docs/studio/concepts/cards/tables)
- BigCommerce Sync integration — real find+update pattern in production code
