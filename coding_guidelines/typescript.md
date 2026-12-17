# Typescript

- KISS to keep it human readable

## JSDOC

### imports

```typescript
// 📦 external dependencies
import { LOG } from '@robert.tools/log';

// 📦 internal dependencies
import { foo } from './index';

// 🧩 types
import type { foo } from './index.d';

// ⚓ CONSTANTS
const FOO = 123;

// 🗃️ export types
export type { FOOBAR } from './index.d';

// 🗃️ API
export { someFn }

```

### method

```typescript
/**
 * 🎯 description
 * @param {string[]} names ➡️ a names array
 * @returns {boolean} 📤 a result
 */
```
