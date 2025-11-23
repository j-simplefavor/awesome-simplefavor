# Awesome SimpleFavor

A curated list of awesome resources for T3 Turbo and Ky - modern tools for building full-stack TypeScript applications.

## Table of Contents

- [T3 Turbo](#t3-turbo)
- [Ky](#ky)
- [Using Ky with T3 Turbo](#using-ky-with-t3-turbo)
- [Resources](#resources)

## T3 Turbo

[T3 Turbo](https://github.com/t3-oss/create-t3-turbo) is a production-ready monorepo starter built on top of the T3 Stack, powered by Turborepo. It provides a complete full-stack TypeScript development environment with best practices built-in.

### Key Features

- **🚀 Turborepo** - High-performance build system for monorepos
- **📱 Next.js** - React framework for production with App Router support
- **⚡ Expo** - Cross-platform mobile development with React Native
- **🔒 tRPC** - End-to-end typesafe APIs without code generation
- **🎨 Tailwind CSS** - Utility-first CSS framework
- **📦 Database** - Type-safe database access with Prisma or Drizzle
- **🔐 Authentication** - NextAuth.js for secure authentication
- **✅ TypeScript** - Full type safety across the entire stack

### Project Structure

```
.
├── apps
│   ├── expo          # React Native mobile app
│   └── nextjs        # Next.js web application
├── packages
│   ├── api           # tRPC API routes
│   ├── auth          # Authentication configuration
│   ├── db            # Database schema and client
│   └── ui            # Shared UI components
└── tooling
    ├── eslint        # Shared ESLint configuration
    ├── prettier      # Shared Prettier configuration
    └── typescript    # Shared TypeScript configuration
```

### Getting Started with T3 Turbo

```bash
# Create a new T3 Turbo project
npx create-t3-turbo@latest

# Install dependencies
pnpm install

# Set up environment variables
cp .env.example .env

# Push database schema
pnpm db:push

# Start development servers
pnpm dev
```

### Benefits

- **Shared Code** - Reuse business logic, types, and components across web and mobile
- **Type Safety** - End-to-end type safety from database to UI
- **Developer Experience** - Fast refresh, great tooling, and excellent DX
- **Scalability** - Monorepo structure that grows with your application
- **Production Ready** - Best practices and optimizations built-in

## Ky

[Ky](https://github.com/sindresorhus/ky) is a tiny and elegant HTTP client based on the browser Fetch API. It's a modern alternative to libraries like Axios with a cleaner API and better defaults.

### Why Ky?

- **📦 Lightweight** - Only ~4KB minified and gzipped
- **🎯 Simple API** - Clean, intuitive interface built on native Fetch
- **🔄 Automatic Retries** - Built-in retry logic with exponential backoff
- **⏱️ Timeout Support** - Request timeout handling out of the box
- **🔍 Error Handling** - Better error messages and HTTP error throwing
- **🪝 Hooks** - beforeRequest, beforeRetry, afterResponse hooks
- **🌐 TypeScript** - First-class TypeScript support
- **🔧 Extensible** - Easy to customize with hooks and options

### Basic Usage

```typescript
import ky from 'ky';

// Simple GET request
const user = await ky.get('https://api.example.com/users/1').json();

// POST with JSON body
const newUser = await ky.post('https://api.example.com/users', {
  json: {
    name: 'John Doe',
    email: 'john@example.com'
  }
}).json();

// With options
const data = await ky.get('https://api.example.com/data', {
  timeout: 5000,
  retry: 2,
  headers: {
    'Authorization': 'Bearer token'
  }
}).json();
```

### Advanced Features

#### Retry Configuration

```typescript
const api = ky.create({
  retry: {
    limit: 3,
    methods: ['get', 'post'],
    statusCodes: [408, 413, 429, 500, 502, 503, 504],
    backoffLimit: 3000
  }
});
```

#### Request/Response Hooks

```typescript
const api = ky.create({
  hooks: {
    beforeRequest: [
      request => {
        request.headers.set('Authorization', `Bearer ${getToken()}`);
      }
    ],
    afterResponse: [
      async (request, options, response) => {
        // Log or transform response
        console.log(`${request.method} ${request.url}: ${response.status}`);
      }
    ]
  }
});
```

#### Error Handling

```typescript
try {
  const data = await ky.get('https://api.example.com/data').json();
} catch (error) {
  if (error.name === 'HTTPError') {
    const errorJson = await error.response.json();
    console.log(`Server error: ${errorJson.message}`);
  } else if (error.name === 'TimeoutError') {
    console.log('Request timed out');
  }
}
```

## Using Ky with T3 Turbo

While T3 Turbo uses tRPC for API communication (which provides end-to-end type safety), you might need Ky for:

- **External APIs** - Calling third-party REST APIs
- **Server-Side Requests** - Making HTTP requests in API routes or server components
- **Non-tRPC Endpoints** - Legacy REST endpoints or microservices

### Example: API Utility in T3 Turbo

```typescript
// packages/api/src/clients/external.ts
import ky from 'ky';

export const externalApi = ky.create({
  prefixUrl: process.env.EXTERNAL_API_URL,
  timeout: 10000,
  retry: 2,
  hooks: {
    beforeRequest: [
      request => {
        request.headers.set('Authorization', `Bearer ${process.env.API_KEY}`);
      }
    ]
  }
});

// Usage in tRPC router
export const externalRouter = createTRPCRouter({
  getData: publicProcedure
    .input(z.object({ id: z.string() }))
    .query(async ({ input }) => {
      const data = await externalApi
        .get(`data/${input.id}`)
        .json<DataResponse>();
      return data;
    })
});
```

### Installation in T3 Turbo

```bash
# In your T3 Turbo monorepo
cd packages/api
pnpm add ky

# For use in Next.js app
cd apps/nextjs
pnpm add ky
```

## Resources

### T3 Turbo

- [Official Repository](https://github.com/t3-oss/create-t3-turbo)
- [T3 Stack Documentation](https://create.t3.gg/)
- [Turborepo Documentation](https://turbo.build/repo)
- [tRPC Documentation](https://trpc.io/)
- [Next.js Documentation](https://nextjs.org/docs)
- [Expo Documentation](https://docs.expo.dev/)

### Ky

- [Official Repository](https://github.com/sindresorhus/ky)
- [API Documentation](https://github.com/sindresorhus/ky#api)
- [Migration from Axios](https://github.com/sindresorhus/ky#comparison)

### Related Projects

- [create-t3-app](https://create.t3.gg/) - T3 Stack for single Next.js apps
- [tRPC](https://trpc.io/) - End-to-end typesafe APIs
- [Prisma](https://www.prisma.io/) - Next-generation ORM
- [Drizzle](https://orm.drizzle.team/) - TypeScript ORM
- [TanStack Query](https://tanstack.com/query) - Powerful data synchronization

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

MIT

---

Made with ❤️ by the TypeScript community
