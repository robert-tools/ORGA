# Testing Snippets

## mocking API function

* FN same as others, not API.*

```typescript
import * as API from './github';

// 👻 MOCK: mockFn
const mockFn = (arg1, arg2, arg3) => arg3 ? 'someComplexResult' : 'other';

describe('myFn()', () => {
  const FN = myFn;
  let spy: jest.SpyInstance;
  beforeEach(() => {
      // simple mock
      spy = jest.spyOn(API, 'myFn').mockImplementation(() => 'someValue');
  
      // longer mock
      spy = jest.spyOn(API, 'myFn').mockImplementation(mockFn);
  });
  
  afterEach(() => {
      spy.mockRestore();
  });
});

```
