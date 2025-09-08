# ✅ Testing Patterns (RTL + Jest)

## 🏁 Setup (Jest + RTL)
```js
// jest.setup.js
import '@testing-library/jest-dom';
```

```js
// jest.config.js (or in package.json → jest)
module.exports = {
  setupFilesAfterEnv: ['<rootDir>/jest.setup.js'],
  testEnvironment: 'jsdom',
};
```

---

## 🧪 Component Tests (React Testing Library)

**Basic render + interaction**
```jsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import Counter from './Counter';

test('increments count', async () => {
  render(<Counter />);

  await userEvent.click(screen.getByRole('button', { name: /increment/i }));
  expect(screen.getByText(/count: 1/i)).toBeInTheDocument();
});
```

**Async UI (loading → success)**
```jsx
import { render, screen } from '@testing-library/react';
import App from './App';

test('loads and shows data', async () => {
  render(<App />);
  expect(screen.getByText(/loading/i)).toBeInTheDocument();
  expect(await screen.findByText(/welcome, alice/i)).toBeInTheDocument(); // waits
});
```

**Form inputs (user-event is key)**
```jsx
test('submits form', async () => {
  render(<Login />);
  await userEvent.type(screen.getByLabelText(/email/i), 'a@b.com');
  await userEvent.type(screen.getByLabelText(/password/i), 'secret');
  await userEvent.click(screen.getByRole('button', { name: /sign in/i }));
  expect(await screen.findByText(/redirecting/i)).toBeInTheDocument();
});
```

---

## 🧭 Routing, Context, Providers

**MemoryRouter**
```jsx
import { MemoryRouter, Route, Routes } from 'react-router-dom';
import { render, screen } from '@testing-library/react';
import User from './User';

test('renders user route', () => {
  render(
    <MemoryRouter initialEntries={['/users/42']}> 
      <Routes>
        <Route path="/users/:id" element={<User />} />
      </Routes>
    </MemoryRouter>
  );
  expect(screen.getByText(/user: 42/i)).toBeInTheDocument();
});
```

**Custom render with providers**
```jsx
// test-utils.js
import { render } from '@testing-library/react';
import { MyProvider } from '../state';

const customRender = (ui, options) =>
  render(<MyProvider>{ui}</MyProvider>, options);

export * from '@testing-library/react';
export { customRender as render };
```

Usage:
```jsx
import { render, screen } from './test-utils';
render(<Dashboard />);
```

---

## 🌐 Mocking Data Fetching

**Jest mock (quick & local)**
```jsx
global.fetch = jest.fn(() =>
  Promise.resolve({ json: () => Promise.resolve({ name: 'Alice' }) })
);

afterEach(() => jest.resetAllMocks());
```

**MSW (Mock Service Worker) – realistic & recommended**
```jsx
// test/server.js
import { setupServer } from 'msw/node';
import { rest } from 'msw';

export const server = setupServer(
  rest.get('/api/user', (_req, res, ctx) =>
    res(ctx.json({ name: 'Alice' }))
  )
);
```

```jsx
// jest.setup.js
import { server } from './test/server';
beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

---

## 🪝 Testing Hooks

**renderHook (from @testing-library/react)**
```jsx
import { renderHook, act } from '@testing-library/react';
import useCounter from './useCounter';

test('increments', () => {
  const { result } = renderHook(() => useCounter());
  act(() => result.current.inc());
  expect(result.current.count).toBe(1);
});
```

**Hook with context**
```jsx
const wrapper = ({ children }) => <MyProvider>{children}</MyProvider>;
renderHook(() => useThing(), { wrapper });
```

---

## 🧯 Error Boundaries

```jsx
import { render } from '@testing-library/react';
import ErrorBoundary from './ErrorBoundary';

const Problem = () => { throw new Error('boom'); };

test('shows fallback on error', () => {
  const spy = vi.spyOn(console, 'error').mockImplementation(() => {}); // or jest.spyOn
  const { getByText } = render(
    <ErrorBoundary>
      <Problem />
    </ErrorBoundary>
  );
  expect(getByText(/something went wrong/i)).toBeInTheDocument();
  spy.mockRestore();
});
```

---

## 🔍 Query Best Practices

- Prefer accessible queries in this order:  
  `getByRole` > `getByLabelText` > `getByPlaceholderText` > `getByText` > `getByTestId`
- For async results use `findBy*`; for non-existent use `queryBy*`.
- Avoid `getByTestId` unless there’s no accessible alternative.

---

## 🧹 Test Hygiene

```js
// RTL auto-cleans between tests; still useful:
afterEach(() => {
  jest.clearAllMocks();
  // cleanup() not needed with RTL v14+ auto cleanup
});
```

- Tests should assert **behavior**, not implementation details.
- Avoid snapshot-testing large trees; prefer specific assertions.
- Keep tests fast, isolated, and deterministic.

---

## 🧱 Integration-ish Example

```jsx
test('happy path: fetches, filters, selects', async () => {
  render(<UsersPage />);

  await userEvent.type(screen.getByRole('textbox', { name: /search/i }), 'ali');
  await userEvent.click(screen.getByRole('button', { name: /search/i }));

  const row = await screen.findByRole('row', { name: /alice/i });
  await userEvent.click(within(row).getByRole('button', { name: /select/i }));

  expect(screen.getByRole('status')).toHaveTextContent(/selected: alice/i);
});
```

---

## 🧰 Handy Utilities Snippets

**Wait for non-deterministic updates**
```jsx
import { waitFor } from '@testing-library/react';

await waitFor(() => {
  expect(screen.getByText(/done/i)).toBeInTheDocument();
});
```

**Fire keyboard + pointer**
```jsx
await userEvent.keyboard('[Tab][Enter]');
await userEvent.pointer({ keys: '[MouseLeft]', target: screen.getByText(/ok/i) });