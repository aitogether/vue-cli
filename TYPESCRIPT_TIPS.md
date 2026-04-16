# TypeScript Tips for Vue CLI

## Quick Setup

1. Create project with TypeScript:
   ```bash
   vue create my-project
   # Select TypeScript feature
   ```

2. Add to existing project:
   ```bash
   vue add typescript
   ```

## Common Configuration

Update `tsconfig.json`:
```json
{
  "compilerOptions": {
    "strict": true,
    "jsx": "preserve",
    "moduleResolution": "node"
  }
}
```

## Troubleshooting

- **Import errors**: Check tsconfig.json paths
- **JSX issues**: Enable jsx in compilerOptions
- **Module resolution**: Use "node" strategy

