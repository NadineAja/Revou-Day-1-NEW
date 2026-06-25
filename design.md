# Design Document: Climbing Wall Interactive

## Overview

Proyek ini adalah sebuah *game* panjat tebing berbasis browser yang dibangun dengan **vanilla HTML, CSS, dan JavaScript** — tanpa framework atau build tool. Pengguna memilih karakter avatar, kemudian mengendalikannya memanjat dinding virtual dengan mengklik *holds*. Pengalaman yang ingin dicapai adalah visual yang hidup, responsif di berbagai perangkat, dan mudah dimuat.

Arsitektur mengikuti pola **komponen berbasis state** ringan: satu `GameState` tunggal menjadi *source of truth*, dan setiap interaksi memodifikasi state tersebut lalu memicu render ulang. Tidak ada virtual DOM; semua rendering dilakukan langsung ke DOM/Canvas dengan manipulasi JavaScript murni.

Karena tidak ada bundler, semua file JavaScript dimuat sebagai modul ES native (`<script type="module">`), yang didukung penuh oleh semua browser modern.

---

## Architecture

### Diagram Komponen

```
┌─────────────────────────────────────────────────────────────┐
│                        index.html                           │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                    main.js  (entry)                   │   │
│  │                                                       │   │
│  │   ┌─────────────────┐   ┌─────────────────────────┐  │   │
│  │   │ CharacterSelector│   │      GameSession         │  │   │
│  │   │  (selector.js)  │   │      (session.js)        │  │   │
│  │   └────────┬────────┘   └───────────┬─────────────┘  │   │
│  │            │ onStart(char)           │                 │   │
│  │            └─────────────────────────                 │   │
│  │                                     │                 │   │
│  │              ┌──────────────────────┴──────────────┐  │   │
│  │              │           GameState                  │  │   │
│  │              │           (state.js)                 │  │   │
│  │              └──┬──────────────┬────────────────────┘  │   │
│  │                 │              │                        │   │
│  │    ┌────────────▼───┐   ┌──────▼──────────┐           │   │
│  │    │  InputHandler   │   │    Renderer      │           │   │
│  │    │ (input.js)     │   │  (renderer.js)   │           │   │
│  │    └────────────────┘   └──────┬──────────┘           │   │
│  │                                │                       │   │
│  │                         ┌──────▼──────────┐           │   │
│  │                         │    Animator      │           │   │
│  │                         │  (animator.js)   │           │   │
│  │                         └─────────────────┘           │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### Alur Data

1. `main.js` mengatur tampilan awal `CharacterSelector`.
2. Setelah Player memilih karakter dan mengklik mulai, `CharacterSelector` memanggil callback `onStart(character)`.
3. `main.js` membuat `GameSession` baru dengan karakter yang dipilih.
4. `GameSession` membuat `GameState`, lalu menginstansiasi `Renderer`, `InputHandler`, dan `Animator`.
5. `InputHandler` menangkap klik/sentuhan → memanggil `GameState.tryMoveTo(holdId)`.
6. `GameState.tryMoveTo` memvalidasi jarak, mengubah state, lalu memicu `Animator.play(from, to)`.
7. `Animator` menjalankan animasi CSS/JS, lalu memanggil `Renderer.render(gameState)` di akhir.
8. `Renderer` menulis ulang DOM/Canvas berdasarkan `GameState`.

### Struktur File

```
index.html
style.css
js/
  main.js            ← entry point, routing antar layar
  state.js           ← GameState dan model data
  selector.js        ← CharacterSelector UI
  session.js         ← GameSession (koordinasi komponen)
  renderer.js        ← Renderer (DOM rendering)
  animator.js        ← Animator (CSS transitions / rAF)
  input.js           ← InputHandler (click + touch)
  wallGenerator.js   ← generate layout holds
  particles.js       ← efek partikel ringan
assets/
  characters/        ← gambar karakter (PNG/SVG)
  wall/              ← tekstur/dekorasi dinding (opsional)
```

---

## Components and Interfaces

### GameState (`state.js`)

Menyimpan seluruh state game sebagai plain object yang dapat di-snapshot.

```js
// Public API
class GameState {
  constructor(character, holds) {}

  /** Coba pindahkan karakter ke hold target. Kembalikan hasil. */
  tryMoveTo(holdId): { success: boolean, reason?: 'unreachable'|'animating' }

  /** Tandai hold sebagai sudah dikunjungi. */
  visitHold(holdId): void

  /** Reset state ke kondisi awal session. */
  reset(): void

  /** Hitung persentase ketinggian karakter (0–100). */
  getHeightPercent(): number

  /** Apakah karakter sudah mencapai hold puncak? */
  isWon(): boolean

  /** Subscribe ke perubahan state. */
  subscribe(listener: (state) => void): () => void
}
```

#### Shape State Internal

```js
{
  character: Character,       // karakter yang dipilih
  holds: Hold[],              // semua hold
  currentHoldId: string,      // id hold karakter saat ini
  visitedHoldIds: Set<string>,
  isAnimating: boolean,       // apakah animasi sedang berjalan
  isWon: boolean
}
```

---

### CharacterSelector (`selector.js`)

```js
class CharacterSelector {
  constructor(container: HTMLElement, onStart: (char: Character) => void) {}
  render(): void    // tampilkan UI pemilihan
  destroy(): void   // bersihkan DOM
}
```

---

### GameSession (`session.js`)

```js
class GameSession {
  constructor(container: HTMLElement, character: Character) {}
  start(): void
  restart(): void   // reset state, render ulang
  end(): void       // hentikan session, bersihkan listener
}
```

---

### Renderer (`renderer.js`)

```js
class Renderer {
  constructor(container: HTMLElement) {}

  /** Render ulang seluruh game wall berdasarkan state snapshot. */
  render(state: GameState): void

  /** Tampilkan overlay kemenangan. */
  showWinOverlay(onPlayAgain: () => void, onChangeChar: () => void): void

  /** Hapus overlay kemenangan. */
  hideWinOverlay(): void
}
```

Renderer menulis ke DOM HTML biasa (tidak menggunakan Canvas) untuk kemudahan aksesibilitas dan kemudahan penambahan `aria-label`.

---

### InputHandler (`input.js`)

```js
class InputHandler {
  constructor(wallElement: HTMLElement, state: GameState) {}
  attach(): void    // pasang event listener
  detach(): void    // lepas event listener
}
```

Menangani `click` dan `touchend`. Selama `state.isAnimating === true`, semua input diabaikan.

---

### Animator (`animator.js`)

```js
class Animator {
  /**
   * Animasikan karakter dari hold asal ke hold tujuan.
   * duration dihitung linear: 300ms (min) – 600ms (maks) berdasarkan jarak.
   * Kembalikan Promise yang resolve saat animasi selesai.
   */
  play(fromHold: Hold, toHold: Hold): Promise<void>
}
```

Implementasi menggunakan `requestAnimationFrame` + interpolasi linier (lerp), atau CSS `transition` pada elemen karakter.

---

### WallGenerator (`wallGenerator.js`)

```js
/**
 * Generate layout hold yang valid:
 * - minimal 15 hold
 * - tidak tumpang tindih
 * - setiap hold punya ≥1 hold lain yang reachable
 * - satu hold paling bawah (start) dan satu paling atas (goal)
 */
function generateWall(wallWidth: number, wallHeight: number): Hold[]
```

---

### Particles (`particles.js`)

```js
/**
 * Tampilkan efek partikel/debu di posisi (x, y) selama duration ms.
 */
function spawnParticles(x: number, y: number, duration: number): void
```

---

## Data Models

### Character

```js
/**
 * @typedef {Object} Character
 * @property {string} id          - ID unik, e.g. "climber-a"
 * @property {string} name        - Nama tampilan, e.g. "Alex"
 * @property {string} imageSrc    - Path ke gambar ilustrasi
 * @property {string} spriteSrc   - Path ke sprite animasi
 */
```

Daftar karakter di-hardcode di `main.js` (minimal 3 entri).

### Hold

```js
/**
 * @typedef {Object} Hold
 * @property {string}  id          - ID unik, e.g. "hold-0"
 * @property {number}  x           - Posisi X dalam piksel (relatif terhadap wall)
 * @property {number}  y           - Posisi Y dalam piksel (0 = paling atas wall)
 * @property {boolean} isStart     - true hanya untuk hold paling bawah
 * @property {boolean} isGoal      - true hanya untuk hold paling atas
 * @property {boolean} visited     - apakah hold pernah dikunjungi
 */
```

### GameConfig

```js
/**
 * @typedef {Object} GameConfig
 * @property {number} minHolds          - 15 (default)
 * @property {number} holdSizePx        - 44 (minimum touch target)
 * @property {number} reachSteps        - 2 (maks langkah untuk reachable)
 * @property {number} animMinMs         - 300
 * @property {number} animMaxMs         - 600
 * @property {number} shakeMs           - 200–400
 * @property {number} particleDurationMs - 300–600
 */
```

### Reachability

Hold dianggap **reachable** dari posisi karakter saat ini bila Euclidean distance ke hold tersebut `≤ reachThreshold`. Threshold dihitung saat `generateWall` selesai: yaitu `2 × maxNeighborDistance`, di mana `maxNeighborDistance` adalah jarak maksimum antara dua hold bersebelahan dalam layout.

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Karakter selalu ada di hold yang valid

*For any* state game yang valid, ID hold yang ditempati karakter (`currentHoldId`) HARUS selalu merujuk ke salah satu hold dalam daftar `holds`.

**Validates: Requirements 2.4**

---

### Property 2: Hold yang dikunjungi hanya bertambah, tidak berkurang

*For any* urutan klik yang valid, himpunan `visitedHoldIds` setelah N perpindahan HARUS merupakan superset dari `visitedHoldIds` setelah N-1 perpindahan (set hanya bertambah selama satu session).

**Validates: Requirements 2.3, 3.1**

---

### Property 3: Hold tidak reachable → posisi karakter tidak berubah

*For any* state game dan hold target yang tidak reachable, memanggil `tryMoveTo(holdId)` HARUS mengembalikan `{ success: false }` dan `currentHoldId` HARUS tetap sama seperti sebelum pemanggilan.

**Validates: Requirements 3.3, 3.4**

---

### Property 4: Durasi animasi proporsional terhadap jarak

*For any* dua hold asal dan tujuan yang reachable, durasi animasi yang dihitung HARUS berada dalam rentang [300ms, 600ms] dan HARUS berskala secara linear dengan jarak Euclidean antara dua hold tersebut.

**Validates: Requirements 3.2**

---

### Property 5: Persentase ketinggian monoton tidak menurun sepanjang permainan normal

*For any* urutan perpindahan yang valid (dari bawah ke atas), nilai `getHeightPercent()` setelah setiap perpindahan HARUS lebih besar atau sama dengan nilai sebelumnya — artinya karakter tidak dapat "turun" bila Player selalu mengklik hold yang lebih tinggi.

**Validates: Requirements 2.5**

---

### Property 6: Reset menghasilkan state identik dengan state awal session

*For any* session game yang telah berjalan beberapa langkah, memanggil `reset()` HARUS menghasilkan state yang identik dengan state saat session pertama dimulai: `currentHoldId === startHoldId`, `visitedHoldIds` berisi hanya hold start, dan `isAnimating === false`.

**Validates: Requirements 5.2**

---

### Property 7: Layout hold memenuhi invariant konektivitas

*For any* layout hold yang dihasilkan oleh `generateWall`, setiap hold HARUS memiliki setidaknya satu hold lain yang reachable dari posisinya, sehingga tidak ada hold yang terisolasi (dead-end tanpa jalan keluar).

**Validates: Requirements 2.2**

---

### Property 8: Hold yang dirender memiliki area sentuh yang cukup

*For any* viewport dengan lebar ≥ 320 CSS piksel, setiap elemen hold yang dirender ke DOM HARUS memiliki dimensi efektif (lebar dan tinggi) minimal 44 CSS piksel.

**Validates: Requirements 6.1**

---

## Error Handling

### Klik Tanpa Karakter Dipilih

- `CharacterSelector` memeriksa `selectedCharacter !== null` sebelum memanggil `onStart`.
- Jika null, menampilkan elemen `<p role="alert">` berisi pesan error yang terlihat di viewport.

### Hold Tidak Reachable

- `GameState.tryMoveTo` mengembalikan `{ success: false, reason: 'unreachable' }`.
- `InputHandler` meneruskan ke `Renderer.showShake(holdEl)` (animasi shake CSS 200–400ms).
- Posisi karakter tidak berubah.

### Klik Saat Animasi Berjalan

- `InputHandler` memeriksa `state.isAnimating` sebelum memproses klik.
- Jika `true`, event diabaikan sepenuhnya (tidak ada feedback tambahan ke Player).

### Aset Gagal Dimuat

- Gambar karakter menggunakan `<img onerror="...">` yang fallback ke placeholder SVG inline.
- Tidak ada hard crash; game tetap dapat dimainkan dengan placeholder.

### Layout Hold Tidak Valid

- `generateWall` memvalidasi hasilnya setelah generasi: cek jumlah hold ≥ 15, cek setiap hold punya tetangga reachable.
- Jika validasi gagal (sangat jarang terjadi karena ukuran wall kecil), fungsi mencoba ulang sekali, lalu fallback ke layout statis yang sudah dikurasi.

### Perangkat Tidak Mendukung ES Modules

- `index.html` menyertakan `<script nomodule>` yang menampilkan banner informatif ("Browser Anda tidak didukung, silakan perbarui.").

---

## Testing Strategy

### Pendekatan Pengujian

Proyek ini menggunakan **dua lapisan pengujian yang saling melengkapi**:

1. **Unit tests + Example-based tests** — untuk kasus spesifik, edge case, dan integrasi antar komponen.
2. **Property-based tests** — untuk properti universal yang harus berlaku di seluruh ruang input.

Karena proyek adalah vanilla JS tanpa framework, stack pengujian yang dipilih adalah:
- **[Vitest](https://vitest.dev/)** sebagai test runner (mendukung ES modules secara native).
- **[fast-check](https://github.com/dubzzz/fast-check)** sebagai library property-based testing.

Semua file test ditempatkan di `tests/` dengan format `*.test.js`.

---

### Unit Tests (Example-Based)

| Area | Kasus yang Diuji |
|------|-----------------|
| `CharacterSelector` | Menampilkan ≥3 karakter; pesan error muncul saat mulai tanpa pilih; memilih karakter A membatalkan karakter B |
| `GameState` | `tryMoveTo` ke hold reachable berhasil; `tryMoveTo` ke hold unreachable gagal; `reset()` mengembalikan ke hold start |
| `WallGenerator` | Menghasilkan ≥15 hold; tidak ada tumpang tindih; ada hold start dan goal |
| `Animator` | Promise resolve setelah durasi selesai; durasi dalam rentang [300, 600]ms |
| `Renderer` | Hold yang dikunjungi memiliki class CSS berbeda; overlay kemenangan muncul saat `isWon` |
| Aksesibilitas | Setiap hold DOM memiliki atribut `aria-label` |

---

### Property-Based Tests

Library: **fast-check** — dikonfigurasi minimum **100 iterasi per properti**.

Setiap property test diberi tag komentar:
```
// Feature: climbing-wall-interactive, Property N: <deskripsi singkat>
```

#### Property 1: Karakter selalu di hold yang valid

```js
// Feature: climbing-wall-interactive, Property 1: currentHoldId selalu valid
fc.property(
  fc.array(fc.nat(), { minLength: 0, maxLength: 50 }), // urutan klik acak
  (clickSequence) => {
    const state = new GameState(mockChar, generateWall(...));
    for (const idx of clickSequence) {
      state.tryMoveTo(state.holds[idx % state.holds.length].id);
    }
    return state.holds.some(h => h.id === state.currentHoldId);
  }
)
```

**Validates: Requirements 2.4**

#### Property 2: visitedHoldIds hanya bertambah

```js
// Feature: climbing-wall-interactive, Property 2: visitedHoldIds hanya bertambah
fc.property(
  fc.array(fc.nat(), { minLength: 1, maxLength: 30 }),
  (clicks) => {
    const state = ...;
    let prev = new Set(state.visitedHoldIds);
    for (const idx of clicks) {
      state.tryMoveTo(holds[idx % holds.length].id);
      const curr = new Set(state.visitedHoldIds);
      // curr harus superset dari prev
      if (![...prev].every(id => curr.has(id))) return false;
      prev = curr;
    }
    return true;
  }
)
```

**Validates: Requirements 2.3, 3.1**

#### Property 3: Hold tidak reachable → posisi tidak berubah

```js
// Feature: climbing-wall-interactive, Property 3: hold unreachable tidak mengubah posisi
fc.property(
  fc.record({ state: arbGameState(), unreachableHold: arbUnreachableHold() }),
  ({ state, unreachableHold }) => {
    const before = state.currentHoldId;
    const result = state.tryMoveTo(unreachableHold.id);
    return result.success === false && state.currentHoldId === before;
  }
)
```

**Validates: Requirements 3.3, 3.4**

#### Property 4: Durasi animasi linear dalam [300, 600]ms

```js
// Feature: climbing-wall-interactive, Property 4: durasi animasi dalam rentang valid
fc.property(
  fc.record({ from: arbHold(), to: arbReachableHold() }),
  ({ from, to }) => {
    const dist = euclidean(from, to);
    const duration = calcAnimationDuration(dist, minDist, maxDist);
    return duration >= 300 && duration <= 600;
  }
)
```

**Validates: Requirements 3.2**

#### Property 5: Persentase ketinggian monoton tidak menurun

```js
// Feature: climbing-wall-interactive, Property 5: heightPercent tidak turun saat naik
fc.property(
  arbAscendingMoveSequence(),
  (moves) => {
    const state = ...;
    let prev = state.getHeightPercent();
    for (const holdId of moves) {
      state.tryMoveTo(holdId);
      const curr = state.getHeightPercent();
      if (curr < prev) return false;
      prev = curr;
    }
    return true;
  }
)
```

**Validates: Requirements 2.5**

#### Property 6: Reset menghasilkan state identik dengan awal

```js
// Feature: climbing-wall-interactive, Property 6: reset idempoten terhadap initial state
fc.property(
  fc.array(fc.nat(), { minLength: 1, maxLength: 20 }),
  (clicks) => {
    const state = new GameState(char, holds);
    const initialSnapshot = state.snapshot();
    for (const idx of clicks) state.tryMoveTo(holds[idx % holds.length].id);
    state.reset();
    return deepEqual(state.snapshot(), initialSnapshot);
  }
)
```

**Validates: Requirements 5.2**

#### Property 7: Layout hold memenuhi invariant konektivitas

```js
// Feature: climbing-wall-interactive, Property 7: setiap hold punya tetangga reachable
fc.property(
  fc.record({ w: fc.integer({ min: 320, max: 1200 }), h: fc.integer({ min: 1000, max: 4000 }) }),
  ({ w, h }) => {
    const holds = generateWall(w, h);
    return holds.every(hold =>
      holds.some(other => other.id !== hold.id && isReachable(hold, other))
    );
  }
)
```

**Validates: Requirements 2.2**

#### Property 8: Area sentuh hold ≥ 44×44px di viewport ≥ 320px

```js
// Feature: climbing-wall-interactive, Property 8: hold memiliki area sentuh cukup
fc.property(
  fc.integer({ min: 320, max: 1920 }),
  (viewportWidth) => {
    document.documentElement.style.setProperty('--vw', `${viewportWidth}px`);
    const renderer = new Renderer(container);
    renderer.render(mockState);
    const holdEls = container.querySelectorAll('[data-hold]');
    return [...holdEls].every(el => {
      const r = el.getBoundingClientRect();
      return r.width >= 44 && r.height >= 44;
    });
  }
)
```

**Validates: Requirements 6.1**

---

### Integration & Smoke Tests

| Test | Jenis | Deskripsi |
|------|-------|-----------|
| Alur penuh: pilih karakter → mulai → klik hold → menang | Integration | Simulasi satu sesi penuh |
| Touch input identik dengan mouse | Integration | Dispatch `touchend` vs `click` di hold yang sama, bandingkan state |
| Asset loading ≤ 3 detik | Smoke | Ukur waktu muat dengan `PerformanceObserver` di browser |
| 30 FPS selama animasi | Smoke | `requestAnimationFrame` timing selama 2 detik animasi berturut-turut |

---

### Catatan Konfigurasi Pengujian

- Vitest dikonfigurasi dengan `environment: 'jsdom'` untuk simulasi DOM.
- `fast-check` dikonfigurasi dengan `{ numRuns: 100 }` minimum per properti.
- Snapshot aset (gambar) di-mock sebagai string URL selama unit test agar tidak bergantung pada file system.
