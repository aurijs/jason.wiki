# Welcome to the **jason** wiki! 📦

## Introduction

### Overview

Jason is a tool for building local NoSQL databases with JSON 😉. Built with typescript and no dependencies, it generates a collection and documents inside it.

### Getting Started

To get started, of course, install it first.

```bash
bun add -D @aurios/jason
```
```bash
pnpm add -D @aurios/jason
```

Then you'll need to make interfaces, but skip this if you don't care about Code Completion.
```typescript
interface User {
  name: string;
  age: number;
  email: string;
}

interface Post {
  userId: string;
  content: string;
  postedDate: string;
  published: boolean;
}

interface IDatabase {
  user: User[];
  post: Post[];
}
```

After making your interface, start your database.
```typescript
// usually on a '.src/db.ts' file

import {JasonDB} from '@aurios/jason"
const db = new JasonDB<IDatabase>('my-awesome-database'); // defaults to db
```

Now make you big collections, it'll infere the types from `IDatabase`.
```typescript

const userCollection = await db.collection('user');
const postCollection = await db.collection('post');
```

The user and post collections will be correctly typed.
Even database keys can autocomplete.



