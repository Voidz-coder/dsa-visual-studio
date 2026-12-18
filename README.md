# DSA Visual Studio (v2.2)

An interactive **2.5D Isometric & 2D Data Structures and Algorithms Learning Studio** packed into a zero-build single HTML application, paired with **227 Striver A2Z LeetCode problems** (with Python, Java, and C solutions) and quick-reference **Big-O Cheatsheets**.

---

## Features

- **19 Interactive Step-by-Step Visual Lessons** across 5 chapters, each with synced Java code highlighting, live telemetry readouts, frame scrubber (`0.5x`–`4x`), auxiliary trace tables, and timeline navigation
- **Dual 3D Isometric & 2D Flat View Toggle**: Switch anytime between sharp-edged 2.5D hatched isometric blocks and clean 2D flat diagrams
- **Enlarged Code Viewer**: Click **Enlarge** on any Learn implementation card or LeetCode solution to inspect readable syntax-highlighted code with one-click copy
- **LeetCode Tracker & Solutions Studio (Striver A2Z)**:
  - **227 problems** ordered `1..227` across **17 topics** in the sidebar with live difficulty counts (**49 Easy**, **139 Medium**, **39 Hard**)
  - Multi-language solution viewer (**Python**: 219, **Java**: 218, **C**: 101 snippets sourced from public LeetCode solutions) with smooth gliding language tabs, skeleton code reveal, solved checkboxes (`localStorage`), and direct **Open on LeetCode** links
- **DSA Visual Cheatsheets**: Complexity bounds table (with instant simulator launch buttons), Infix/Prefix/Postfix collision matrix, AVL imbalance rotation guide, Graph shortest-path selection matrix, and interview pattern triggers
- **Command Palette Search (`Ctrl+K` / `Cmd+K`)**: Jump directly to any lesson, or pre-fill a GitHub issue to request missing topics
- **Light & Dark Themes**: Warm cream paper-and-ink Sunlight theme and Midnight Moonlight dark theme

---

## Curriculum (19 Lessons)

| Chapter | Lessons |
| :--- | :--- |
| **01. Linear Structures** | Linked List, Stack (LIFO), Queue (FIFO & Circular) |
| **02. Sorting Algorithms** | Insertion Sort, Selection Sort, Quick Sort, Merge Sort, Heap Sort |
| **03. Expressions** | Infix / Prefix / Postfix |
| **04. Trees & Graphs** | AVL Self-Balancing Tree, Binary Search, Graph Traversal (BFS & DFS), Dijkstra Shortest Path, Min-Heap (Priority Queue), Trie (Prefix Tree), Topological Sort (Kahn) |
| **05. Hashing, Window & DP** | Hash Table (Probing), Sliding Window (Max Sum), DP Table (Coin Change) |

---

## Keyboard Shortcuts

- `Ctrl + K` / `Cmd + K` — Open Command Palette lesson search
- `←` / `→` — Step backward / forward through execution frames
- `Space` — Play or pause the active simulation
- `R` — Replay the active lesson from frame 1
- `Esc` — Close open search or enlarged code modals

---

## Running Locally & Deploying

Zero build steps or dependencies are required:

1. **Run Locally:** Open `dsa-visual-studio-v2.2.html` directly in any modern browser, or serve the folder over HTTP:
   ```bash
   python -m http.server 8080
   ```
2. **Deploy to Vercel / GitHub Pages:**
   - Rename `dsa-visual-studio-v2.2.html` to `index.html` at your repository root (`./`).
   - On **Vercel**, import the GitHub repo with **Framework Preset** set to `Other` and leave **Build Command** and **Output Directory** empty.

---

## License

MIT License
