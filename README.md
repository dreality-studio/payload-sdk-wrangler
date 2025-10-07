# This is a repro of Payload SDK not working on Cloduflare Workers

## Step 1 - install dependencies

```
pnpm i
```

## Step 2 - develop to see error

```
pnpm dev
```

```

Illegal invocation: function called with incorrect `this` reference. See https://developers.cloudflare.com/workers/observability/errors/#illegal-invocation-errors for details.
```
