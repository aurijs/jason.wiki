# Welcome to the **jason** wiki! 📦

## Introduction

### Overview

Jason is a tool for building local NoSQL databases with JSON 😉. 
Built with TypeScript and zero dependencies, it generates collections and documents with built-in caching and UUID generation.

### Key Features

- 🔒 Type-safe collections and documents
- 📁 Local JSON storage
- 🚀 Zero dependencies
- 💻 Built with TypeScript
- ⚡ Built-in document caching
- 🎯 Automatic UUID generation
- 🔍 Schema validation support

### Getting Started

#### Installation

Choose your preferred package manager:

```bash
# Using bun
bun add -D @aurios/jason

# Using pnpm
pnpm add -D @aurios/jason
```

#### Basic setup

Define your interfaces (optional but recommended for type safety):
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

Initialize your database:
```typescript
// usually in 'src/db.ts'
import { JasonDB } from '@aurios/jason'

const db = new JasonDB<IDatabase>('my-awesome-database') // defaults to 'db'
```

Create collections
```typescript
// Collections are fully typed based on your interfaces!
const userCollection = await db.collection('user')
const postCollection = await db.collection('post')
```

## Documentation
For detailed information about working with collections and documents, check out:

- [Collections](https://github.com/realfakenerd/jason/wiki/Home/Collection) - Learn about CRUD operations, caching, and schema validation

## Next Steps
After setting up your database and collections, you might want to:

- Learn about [collection operations](https://github.com/realfakenerd/jason/wiki/Home/Collection)
- Set up schema validation
- Configure metadata tracking
- Explore caching options

For more detailed examples and API documentation, check out the other wiki pages.
