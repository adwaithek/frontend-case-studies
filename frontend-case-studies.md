# Frontend Case Studies

---

## Handling 100K+ Records in a Product Catalog Table

### Problem

We had an internal admin panel for an e-commerce platform that needed to show 120,000+ SKUs in a searchable, sortable table. The original implementation just rendered everything into the DOM on load.

- Page took 12 seconds to become interactive
- Scrolling was completely unusable, sub-10 FPS
- Filtering froze the tab for 4-6 seconds
- Memory hit 1.8 GB, crashed on lower-end machines

### Approach

Opened the Performance tab in DevTools and saw the main thread blocked for 11 seconds on initial render. All 120K DOM nodes mounted at once. Every filter triggered a full re-render.

Evaluated a few options. Server-side pagination wouldn't work because the team needed instant cross-catalog search. Went with `react-window` for virtualization since it's lightweight and we only had a flat list. Added a Web Worker for sort/search and a debounced input to keep things off the main thread.

### Solution

Virtualized the table so only ~30 rows exist in the DOM at any time:

```tsx
import { FixedSizeList as List } from 'react-window';
import AutoSizer from 'react-virtualized-auto-sizer';

interface Product {
  id: string;
  name: string;
  sku: string;
  price: number;
  category: string;
}

interface RowProps {
  index: number;
  style: React.CSSProperties;
  data: Product[];
}

const ROW_HEIGHT = 48;

const Row = React.memo(({ index, style, data }: RowProps) => {
  const product = data[index];
  return (
    <div style={style} className="table-row">
      <span className="cell-name">{product.name}</span>
      <span className="cell-sku">{product.sku}</span>
      <span className="cell-price">${product.price.toFixed(2)}</span>
      <span className="cell-category">{product.category}</span>
    </div>
  );
});

function ProductTable({ products }: { products: Product[] }) {
  return (
    <AutoSizer>
      {({ height, width }) => (
        <List
          height={height}
          width={width}
          itemCount={products.length}
          itemSize={ROW_HEIGHT}
          itemData={products}
          overscanCount={10}
        >
          {Row}
        </List>
      )}
    </AutoSizer>
  );
}
```

Moved the filtering and sorting into a Web Worker so typing in the search box never blocks the UI:

```ts
self.onmessage = (e: MessageEvent) => {
  const { products, searchTerm, sortField, sortDirection } = e.data;

  let filtered = products;

  if (searchTerm) {
    const lower = searchTerm.toLowerCase();
    filtered = products.filter(
      (p: Product) =>
        p.name.toLowerCase().includes(lower) ||
        p.sku.toLowerCase().includes(lower) ||
        p.category.toLowerCase().includes(lower)
    );
  }

  if (sortField) {
    filtered.sort((a: Product, b: Product) => {
      const aVal = a[sortField as keyof Product];
      const bVal = b[sortField as keyof Product];
      const cmp = aVal < bVal ? -1 : aVal > bVal ? 1 : 0;
      return sortDirection === 'asc' ? cmp : -cmp;
    });
  }

  self.postMessage({ filtered });
};
```

The hook that wires it together with a 200ms debounce on the search term:

```tsx
import { useState, useEffect, useRef, useCallback } from 'react';

function useFilteredProducts(products: Product[]) {
  const [filtered, setFiltered] = useState<Product[]>(products);
  const [search, setSearch] = useState('');
  const [sort, setSort] = useState({ field: '', direction: 'asc' });
  const workerRef = useRef<Worker | null>(null);

  useEffect(() => {
    workerRef.current = new Worker(
      new URL('./filter-worker.ts', import.meta.url)
    );
    workerRef.current.onmessage = (e: MessageEvent) => {
      setFiltered(e.data.filtered);
    };
    return () => workerRef.current?.terminate();
  }, []);

  const debouncedSearch = useDebouncedValue(search, 200);

  useEffect(() => {
    workerRef.current?.postMessage({
      products,
      searchTerm: debouncedSearch,
      sortField: sort.field,
      sortDirection: sort.direction,
    });
  }, [products, debouncedSearch, sort]);

  return { filtered, search, setSearch, sort, setSort };
}

function useDebouncedValue<T>(value: T, delay: number): T {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const timer = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);
  return debounced;
}
```

### Results

| Metric              | Before   | After    |
|---------------------|----------|----------|
| Time to interactive | 12 sec   | 0.8 sec  |
| Scroll FPS          | ~8 FPS   | 60 FPS   |
| Filter response     | 4-6 sec  | ~120 ms  |
| Memory usage        | 1.8 GB   | ~140 MB  |
| DOM nodes           | 120,000+ | ~30      |

### What I Learned

The DOM simply can't handle 100K+ nodes. Virtualization isn't an optimization here, it's a requirement. Pairing it with a Web Worker and a short debounce made the difference between "frozen tab" and "feels instant."

---

## Fixing a Slow Dashboard (3 min down to 3 sec)

### Problem

A SaaS analytics dashboard took over 3 minutes to load. It had 14 widget cards, each hitting its own API, plus several Chart.js charts and a date picker.

- Users sat at a spinner for 3+ minutes after login
- Support tickets piling up: "dashboard is broken"
- Backend APIs were fine individually (200-400ms each)
- The problem was entirely on the frontend

### Approach

Ran the React DevTools Profiler and added Performance API markers. Found three problems stacking on top of each other:

1. Widgets fetched data sequentially -- each `useEffect` waited for the previous widget's state before firing
2. The date picker state sat at the root level, so any change unmounted and remounted all 14 widgets
3. Chart.js instances got destroyed and recreated on every render

### Solution

The original code had a chain of `useEffect` hooks where each widget's fetch depended on the previous one's state:

```tsx
function Dashboard() {
  const [dateRange, setDateRange] = useState(defaultRange);
  const [summary, setSummary] = useState(null);
  const [revenue, setRevenue] = useState(null);
  const [users, setUsers] = useState(null);

  useEffect(() => {
    fetchSummary(dateRange).then(setSummary);
  }, [dateRange]);

  useEffect(() => {
    if (summary) {
      fetchRevenue(dateRange).then(setRevenue);
    }
  }, [summary, dateRange]);

  useEffect(() => {
    if (revenue) {
      fetchUsers(dateRange).then(setUsers);
    }
  }, [revenue, dateRange]);
}
```

Broke each widget into its own component with independent data fetching via React Query. All 14 requests now fire in parallel:

```tsx
function Dashboard() {
  const [dateRange, setDateRange] = useState(defaultRange);

  return (
    <DateRangeContext.Provider value={dateRange}>
      <DatePicker value={dateRange} onChange={setDateRange} />
      <div className="widget-grid">
        <Suspense fallback={<WidgetSkeleton />}>
          <SummaryWidget />
        </Suspense>
        <Suspense fallback={<WidgetSkeleton />}>
          <RevenueWidget />
        </Suspense>
        <Suspense fallback={<WidgetSkeleton />}>
          <UsersWidget />
        </Suspense>
      </div>
    </DateRangeContext.Provider>
  );
}
```

```tsx
function RevenueWidget() {
  const dateRange = useContext(DateRangeContext);
  const { data, isLoading } = useQuery({
    queryKey: ['revenue', dateRange],
    queryFn: () => fetchRevenue(dateRange),
    staleTime: 5 * 60 * 1000,
    placeholderData: keepPreviousData,
  });

  if (isLoading) return <WidgetSkeleton />;

  return (
    <WidgetCard title="Revenue">
      <RevenueChart data={data} />
    </WidgetCard>
  );
}
```

Memoized the widget wrapper so date picker changes don't cascade:

```tsx
const WidgetCard = React.memo(function WidgetCard({
  title,
  children,
}: {
  title: string;
  children: React.ReactNode;
}) {
  return (
    <div className="widget-card">
      <h3>{title}</h3>
      {children}
    </div>
  );
});
```

For Chart.js, the old code destroyed and rebuilt the chart on every data update. Switched to creating the instance once and calling `.update()` when data changes:

```tsx
function RevenueChart({ data }: { data: RevenueData }) {
  const canvasRef = useRef<HTMLCanvasElement>(null);
  const chartRef = useRef<Chart | null>(null);

  useEffect(() => {
    if (!canvasRef.current) return;
    chartRef.current = new Chart(canvasRef.current, {
      type: 'line',
      data: formatChartData(data),
      options: { animation: { duration: 300 } },
    });
    return () => {
      chartRef.current?.destroy();
      chartRef.current = null;
    };
  }, []);

  useEffect(() => {
    if (!chartRef.current) return;
    chartRef.current.data = formatChartData(data);
    chartRef.current.update('none');
  }, [data]);

  return <canvas ref={canvasRef} />;
}
```

### Results

| Metric                    | Before             | After              |
|---------------------------|--------------------|--------------------|
| Full dashboard load       | ~3 min             | ~3 sec             |
| First widget visible      | ~45 sec            | ~0.6 sec           |
| Date range change         | ~20 sec            | ~0.8 sec           |
| Network requests          | 14 serial          | 14 parallel        |
| Re-renders on date change | 14 unmount/remount | 14 data-only       |

### What I Learned

The `useEffect` waterfall was the killer. Each hop added a full round-trip plus a React render cycle. React Query's `placeholderData: keepPreviousData` alone eliminated the flash-of-empty-state that made it feel broken when switching dates. And Chart.js instances are expensive to create -- just calling `.update()` on the existing one cut chart render time by 90%.

---

## Optimizing an API-Heavy Kanban Board

### Problem

Our project management tool's Board View made 47 API calls on initial load. One for each column's tasks, assignees, labels, comment counts, attachment metadata. Unusable on slower connections, and teams with 10+ columns were hitting rate limits.

- 47 parallel requests triggered 429 Too Many Requests
- 3G load time over 30 seconds
- Switching between Board and List view re-fetched everything
- Users with 15+ columns couldn't load the page at all

### Approach

Mapped every request in the Network tab. Found 47 calls, many returning overlapping data -- the same 8 assignees fetched 30+ times (once per card). Categorized them:

- **Critical:** column names and card titles (above the fold)
- **Deferred:** comment counts, attachment previews (only needed on scroll or hover)
- **Redundant:** assignee and label details duplicated across dozens of requests

### Solution

Worked with the backend team to build a consolidated endpoint. One request returns the entire board. On the client side, I normalized the response so shared entities are stored once:

```tsx
async function fetchBoard(boardId: string): Promise<BoardResponse> {
  const response = await api.get(`/boards/${boardId}/full`);
  return response.data;
}

interface NormalizedBoard {
  columns: Record<string, Column>;
  cards: Record<string, Card>;
  users: Record<string, User>;
  labels: Record<string, Label>;
}

function normalizeBoard(raw: BoardResponse): NormalizedBoard {
  const users: Record<string, User> = {};
  const labels: Record<string, Label> = {};
  const cards: Record<string, Card> = {};
  const columns: Record<string, Column> = {};

  for (const col of raw.columns) {
    columns[col.id] = { ...col, cardIds: col.cards.map((c) => c.id) };

    for (const card of col.cards) {
      cards[card.id] = {
        ...card,
        assigneeIds: card.assignees.map((a) => a.id),
        labelIds: card.labels.map((l) => l.id),
      };

      for (const assignee of card.assignees) {
        users[assignee.id] = assignee;
      }
      for (const label of card.labels) {
        labels[label.id] = label;
      }
    }
  }

  return { columns, cards, users, labels };
}
```

Heavy metadata (comments, attachments) loads lazily when a card scrolls into view using Intersection Observer:

```tsx
function KanbanCard({ cardId }: { cardId: string }) {
  const card = useAppSelector((state) => state.board.cards[cardId]);
  const ref = useRef<HTMLDivElement>(null);
  const isVisible = useIntersectionObserver(ref, {
    threshold: 0.1,
    rootMargin: '200px',
  });

  const { data: metadata } = useQuery({
    queryKey: ['card-metadata', cardId],
    queryFn: () => fetchCardMetadata(cardId),
    enabled: isVisible,
    staleTime: 30 * 1000,
  });

  return (
    <div ref={ref} className="kanban-card">
      <h4>{card.title}</h4>
      <AvatarStack userIds={card.assigneeIds} />
      <LabelBadges labelIds={card.labelIds} />

      {metadata && (
        <div className="card-meta">
          <span>{metadata.commentCount} comments</span>
          <span>{metadata.attachmentCount} files</span>
        </div>
      )}
    </div>
  );
}

function useIntersectionObserver(
  ref: React.RefObject<HTMLElement | null>,
  options: IntersectionObserverInit
): boolean {
  const [isVisible, setIsVisible] = useState(false);

  useEffect(() => {
    if (!ref.current) return;
    const observer = new IntersectionObserver(([entry]) => {
      if (entry.isIntersecting) {
        setIsVisible(true);
        observer.disconnect();
      }
    }, options);

    observer.observe(ref.current);
    return () => observer.disconnect();
  }, [ref, options]);

  return isVisible;
}
```

For situations where a consolidated endpoint wasn't available yet, I added a request queue to cap concurrency and avoid 429s:

```tsx
class RequestQueue {
  private queue: Array<() => Promise<void>> = [];
  private active = 0;
  private maxConcurrent: number;

  constructor(maxConcurrent = 6) {
    this.maxConcurrent = maxConcurrent;
  }

  async add<T>(fn: () => Promise<T>): Promise<T> {
    return new Promise((resolve, reject) => {
      this.queue.push(async () => {
        try {
          resolve(await fn());
        } catch (e) {
          reject(e);
        }
      });
      this.flush();
    });
  }

  private async flush() {
    while (this.active < this.maxConcurrent && this.queue.length > 0) {
      this.active++;
      const task = this.queue.shift()!;
      task().finally(() => {
        this.active--;
        this.flush();
      });
    }
  }
}

const apiQueue = new RequestQueue(6);

async function fetchColumnCards(columnId: string) {
  return apiQueue.add(() => api.get(`/columns/${columnId}/cards`));
}
```

### Results

| Metric                      | Before   | After                            |
|-----------------------------|----------|----------------------------------|
| API calls on load           | 47       | 1 (consolidated) + lazy metadata |
| Data transferred            | 4.2 MB   | 800 KB initial                   |
| Rate limit errors (429)     | Frequent | Zero                             |
| Load time (fast connection) | 8 sec    | 1.2 sec                          |
| Load time (3G)              | 30+ sec  | 4 sec                            |

### What I Learned

One consolidated endpoint beats 47 small ones every time. Normalizing shared entities (users, labels) cut 80% of redundant data. And there's no reason to load comment counts for cards that aren't even on screen yet -- Intersection Observer made that trivial.

---

## Debugging a Production Memory Leak

### Problem

A customer support dashboard used by agents on 8-hour shifts was crashing after about 2 hours. Memory grew from 180 MB to over 2 GB, then the browser killed the tab.

- Agents had to refresh every 1-2 hours
- UI got sluggish after about 30 minutes
- No errors in Sentry, just silent degradation then crash
- Never reproduced during dev because our sessions were too short

### Approach

Wrote a Playwright script that automated ticket workflows for 2 hours while tracking `performance.memory.usedJSHeapSize`. Took heap snapshots at 0, 30, and 60 minutes and used Chrome's Comparison view to see what was growing.

Found three separate leaks:

1. WebSocket listeners piling up on every ticket open/close
2. Detached DOM nodes from a tooltip library that never cleaned up
3. A Redux store subscriber that was never unsubscribed

### Solution

**The WebSocket leak** -- a handler was added every time `ticketId` changed, but the old handler was never removed:

```tsx
function useTicketUpdates(ticketId: string) {
  const socket = useContext(WebSocketContext);

  useEffect(() => {
    socket.on('ticket:update', (update) => {
      if (update.ticketId === ticketId) {
      }
    });
  }, [ticketId, socket]);
}
```

Fixed by storing the handler reference and returning a cleanup function:

```tsx
function useTicketUpdates(ticketId: string) {
  const socket = useContext(WebSocketContext);
  const queryClient = useQueryClient();

  useEffect(() => {
    const handler = (update: TicketUpdate) => {
      if (update.ticketId === ticketId) {
        queryClient.setQueryData(
          ['ticket', ticketId],
          (old: Ticket | undefined) =>
            old ? { ...old, ...update.changes } : old
        );
      }
    };

    socket.on('ticket:update', handler);
    return () => {
      socket.off('ticket:update', handler);
    };
  }, [ticketId, socket, queryClient]);
}
```

**The tooltip leak** -- `tippy()` appends nodes to `document.body` and the component never called `.destroy()`:

```tsx
function PriorityBadge({ priority }: { priority: string }) {
  const ref = useRef<HTMLSpanElement>(null);

  useEffect(() => {
    if (!ref.current) return;
    tippy(ref.current, {
      content: `Priority: ${priority}`,
    });
  }, [priority]);

  return <span ref={ref}>{priority}</span>;
}
```

Fixed:

```tsx
function PriorityBadge({ priority }: { priority: string }) {
  const ref = useRef<HTMLSpanElement>(null);

  useEffect(() => {
    if (!ref.current) return;
    const instance = tippy(ref.current, {
      content: `Priority: ${priority}`,
    });
    return () => instance.destroy();
  }, [priority]);

  return <span ref={ref}>{priority}</span>;
}
```

**The Redux leak** -- manual `store.subscribe()` without ever calling the returned unsubscribe function. Every time a user switched tickets, a new subscriber was added and the old one kept running:

```tsx
function TicketDetail({ ticketId }: { ticketId: string }) {
  const store = useStore();
  const [agentNotes, setAgentNotes] = useState('');

  useEffect(() => {
    store.subscribe(() => {
      const state = store.getState();
      const notes = state.tickets[ticketId]?.agentNotes;
      if (notes !== agentNotes) {
        setAgentNotes(notes);
      }
    });
  }, [ticketId]);
}
```

Replaced with `useSelector`, which handles its own cleanup:

```tsx
function TicketDetail({ ticketId }: { ticketId: string }) {
  const agentNotes = useAppSelector(
    (state) => state.tickets[ticketId]?.agentNotes ?? ''
  );
}
```

Also added a runtime memory monitor for staging builds to catch this kind of thing earlier:

```tsx
const LEAK_THRESHOLD_MB = 500;
const CHECK_INTERVAL_MS = 60_000;

function startMemoryMonitor() {
  if (!('memory' in performance)) return;

  let baseline: number | null = null;

  setInterval(() => {
    const mem = (performance as any).memory;
    const usedMB = Math.round(mem.usedJSHeapSize / 1_048_576);

    if (baseline === null) {
      baseline = usedMB;
      return;
    }

    const growth = usedMB - baseline;
    if (growth > LEAK_THRESHOLD_MB) {
      console.error(
        `[Memory Monitor] Heap grew by ${growth}MB (${baseline}MB -> ${usedMB}MB)`
      );
      reportMetric('memory.leak.suspected', { growth, current: usedMB });
    }
  }, CHECK_INTERVAL_MS);
}
```

### Results

| Metric                    | Before             | After                      |
|---------------------------|--------------------|----------------------------|
| Memory after 2 hours      | 2+ GB (crash)      | ~220 MB                    |
| Required page refreshes   | Every 1-2 hrs      | None (stable through 8 hr) |
| Detached DOM nodes (2 hr) | ~15,000            | ~20                        |
| Event listeners (2 hr)    | ~4,000 accumulated | ~60 stable                 |

### What I Learned

Every `useEffect` that adds a listener, subscription, or DOM node needs a cleanup return. That's the rule, no exceptions. The reason this never showed up in dev is obvious in hindsight -- we never kept the page open long enough. The Playwright script that simulated a real shift was what finally caught it. And declarative hooks like `useSelector` and `useQuery` are safer than manual subscriptions because they handle lifecycle internally.

---

## Decision-Making Patterns

| Scenario | Gut Reaction | What Actually Works |
|----------|-------------|---------------------|
| Large dataset rendering | Pagination | Virtualization when users need instant search/scroll |
| Slow dashboard | Optimize individual APIs | Map the request waterfall first |
| Too many API calls | Throttle/debounce | Consolidate endpoints, lazy-load non-critical data |
| Memory growing over time | Add cleanup intervals | Heap snapshot comparison to find the actual source |
| Janky scrolling | CSS `will-change` hacks | Check DOM node count first -- it's usually that |
| Flash of empty state | More spinners | `placeholderData: keepPreviousData` to show stale data while fetching |

---

## Tools Referenced

| Tool | What I Used It For |
|------|--------------------|
| Chrome Performance tab | Main thread blocking, render bottlenecks |
| Chrome Memory tab | Heap snapshots, leak detection via comparison |
| React DevTools Profiler | Component render timing, spotting unnecessary re-renders |
| `react-window` | Virtualized rendering for the 120K row table |
| TanStack Query | Request caching, dedup, stale-while-revalidate |
| Web Workers | Offloading heavy filter/sort from the main thread |
| Intersection Observer | Lazy-loading data when elements scroll into view |
| Playwright | Automated long-session testing for leak reproduction |
