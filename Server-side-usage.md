## 1. Install Dependencies

- `npm install graphql graphqlade`
- `npm install prettier typescript --save-dev`

## 2. Design a GraphQL schema using the GraphQL SDL

- Put all GraphQL schema documents in one directory (`schema` is recommended).
- Non-standard import statements (as comments) are not required.

## 3. Create a code generation script

Create a `gql2ts.js` script.
See [examples/server/gql2ts.js](../tree/main/examples/server/gql2ts.js).
Type completion/IntelliSense should be available.

Add an entry under `scripts` of your `package.json`:

```js
{
  "scripts": {
    "gql2ts": "node gql2ts.js"
  },
}
```

### 4. Run code generation (in watch mode)

- `npm run gql2ts`
- OR `npm run gql2ts -- --watch`

## 5. Set up server

See [examples/server/src/server.ts](../tree/main/examples/server/src/server.ts).
Adjust to your backend framework.

## 6. Implement resolvers

You can now write resolvers for any GraphQL types using the generated
`ResolverMap<TContext>` interface for type-safety and type-inference.

See [examples/server/src/resolvers](../tree/main/examples/server/src/resolvers).

## 7. Iterate on schema and resolvers

- Changes to your schema will be reflected in generated types.
- Adjust implementation to fulfill resolver interfaces.