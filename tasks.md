# Implementation Plan: Climbing Wall Interactive

## Overview

Build a vanilla HTML/CSS/JavaScript climbing wall interactive website with no framework or build step. Implementation proceeds module by module — state → data → layout → rendering → input → animation → particles — then wires everything together in `main.js`. Tests are added alongside the code they verify.

---

## Tasks

- [ ] 1. Set up project structure and tooling
  - Create directory layout: `assets/characters/`, `src/`, `tests/unit/`, `tests/pbt/`, `tests/integration/`
  - Create `index.html` with root element, screen containers (`#character-selector`, `#climbing-wall`), and `<script type="module" src="src/main.js">`
  - Create `styles.css` with CSS custom property `--hold-size: clamp(44px, 6vw, 72px)` and base layout styles for both screens
  - Create `vitest.config.js` with `environment: 'jsdom'` and `globals: true`
  - Create `package.json` with `vitest` and `fast-check` as dev dependencies; add `"test": "vitest --run"` script
  - Create `tests/setup.js` that calls `fc.configureGlobal({ numRuns: 100, verbose: true })`
  - _Requirements: 6.1, 6.3_

- [ ] 2. Implement `state.js` — GameState singleton
  - [ ] 2.1 Write `state.js` with the `GameState` object, `setState(patch)` merge function, and `subscribe(listener)` / `notify()` mechanism
    - Export `GameState`, `setState`, `subscribe`, `getState`
    - Initial state: `screen: 'CHARACTER_SELECTOR'`, `characters: []`, `selectedCharId: null`, `holds: []`, `currentHoldId: null`, `visitedHoldIds: new Set()`, `animating: false`, `wallHeight: 0`
    - `setState` must deep-merge patch and call all registered listeners after each update
    - _Requirements: 1.2, 3.5, 5.2_

  - [ ]* 2.2 Write unit tests for `state.js`
    - Test `setState` merges partial patches correctly
    - Test `subscribe` listeners are called after every `setState`
    - Test initial state fields match spec
    - _File: `tests/unit/state.test.js`_

- [ ] 3. Implement `characters.js` — character data
  - [ ] 3.1 Write `characters.js` with at least 3 `CharacterDef` entries (id, name, illustrationSrc, color), each with a unique `id` and `name`
    - Add placeholder PNG paths under `assets/characters/` (create 3 placeholder files)
    - Export `characters` array
    - _Requirements: 1.1, 1.5_

  - [ ]* 3.2 Write unit tests for `characters.js`
    - Assert `characters.length >= 3`
    - Assert each entry has non-empty `id`, `name`, `illustrationSrc`, `color`
    - Assert all `id` values are unique
    - _File: `tests/unit/characters.test.js`_

- [ ] 4. Implement `holdLayout.js` — hold generation algorithm
  - [ ] 4.1 Write `generateHolds(wallWidth, wallHeight, count = 20)` function
    - Divide wall into a 5-column grid; place one hold per cell with ±20% jitter
    - Enforce minimum 50 px clearance between hold centres
    - Run BFS connectivity check; nudge holds towards nearest neighbour if unreachable in ≤ 2 hops
    - Fall back to a hardcoded reference layout after 50 failed attempts
    - Mark hold with maximum `y` as `isTop = true`; minimum `y` as `isStart = true`
    - _Requirements: 2.1, 2.2_

  - [ ]* 4.2 Write unit tests for `holdLayout.js`
    - Test with a standard 800×3000 wall: assert count ≥ 15, exactly one `isStart`, exactly one `isTop`
    - Test no two holds overlap (all pairwise distances ≥ 50 px)
    - Test fallback triggers when iterations exhausted
    - _File: `tests/unit/holdLayout.test.js`_

  - [ ]* 4.3 Write property test for hold layout (Property 3)
    - **Property 3: Hold Layout Non-Overlapping and Connected**
    - **Validates: Requirements 2.2**
    - Arbitrary: `fc.record({ width: fc.integer({min:320,max:1920}), height: fc.integer({min:1000,max:5000}), count: fc.integer({min:15,max:30}) })`
    - Assert (a) no two bounding boxes overlap, (b) every hold reachable within 2 hops, (c) count ≥ 15
    - _File: `tests/pbt/holdLayout.pbt.test.js`_

- [ ] 5. Implement `renderer.js` — DOM rendering
  - [ ] 5.1 Write `render(state)` dispatcher and `renderCharacterSelector(state)`
    - Build character card elements with `aria-label="Pilih karakter {name}"`, `<img>` and name text
    - Mark selected card with `.char-card--selected` class; clear selection from all others
    - Show `#selector-error` if `selectorError` flag is set in state; hide otherwise
    - _Requirements: 1.1, 1.2, 1.5, 6.5_

  - [ ]* 5.2 Write property test for character selector rendering (Property 1, Property 2)
    - **Property 1: Character Selector Renders All Characters**
    - **Validates: Requirements 1.1, 1.5**
    - **Property 2: Single-Selection Exclusivity**
    - **Validates: Requirements 1.2**
    - Arbitrary P1: `fc.array(characterArb, { minLength: 1 })`
    - Arbitrary P2: `fc.array(characterArb, { minLength: 2 })` + `fc.nat()` (click index)
    - Assert exactly one card per character with img + text label (P1); assert only clicked card is selected (P2)
    - _File: `tests/pbt/charSelector.pbt.test.js`_

  - [ ] 5.3 Write `renderSession(state)` — wall and character positioning
    - Position hold `<div>` elements absolutely with `style.left` / `style.bottom`; set `data-hold-id` attribute and `aria-label`
    - Apply `.hold--visited` to visited holds, `.hold--reachable` to reachable holds (call `getReachableSet`)
    - Render character sprite at `(hold.x, hold.y + holdSize)` using `style.left` / `style.bottom`
    - Update `#progress-bar` width and `#progress-text` text content
    - Show/hide `#win-overlay`
    - _Requirements: 2.3, 2.4, 2.5, 4.1, 6.5_

  - [ ]* 5.4 Write property tests for renderer session state (Property 4, Property 5, Property 12, Property 13, Property 14)
    - **Property 4: Visited Hold State Distinction**
    - **Validates: Requirements 2.3**
    - **Property 5: Progress Percentage is a Pure Function of Position**
    - **Validates: Requirements 2.5**
    - **Property 12: Touch Target Size ≥ 44×44 CSS px**
    - **Validates: Requirements 6.1**
    - **Property 13: All Interactive Elements Have aria-label**
    - **Validates: Requirements 6.5**
    - **Property 14: Hover State Reflects Reachability**
    - **Validates: Requirements 4.1**
    - _File: `tests/pbt/renderer.pbt.test.js`_

  - [ ] 5.5 Write `renderWin(state)` — win overlay
    - Render win overlay with "Main Lagi" and "Ganti Karakter" buttons
    - Add `aria-label` to both buttons
    - _Requirements: 3.6, 5.5_

  - [ ]* 5.6 Write unit tests for renderer
    - Test `#progress-bar` width formula: `round((wallHeight - holdY) / wallHeight * 100)` clamped to [0, 100]
    - Test `.hold--visited` applied after hold marked visited; test `.hold--reachable` applied only to reachable holds
    - _File: `tests/unit/progress.test.js`_

- [ ] 6. Implement reachability logic inside `holdLayout.js`
  - [ ] 6.1 Add `isReachable(targetId, currentId, holds)` and `getReachableSet(currentId, holds)` exports to `holdLayout.js`
    - BFS up to 2 hops; adjacency = holds within `MAX_ADJACENT_DIST = 2 * (wallWidth / 5)` px
    - `getReachableSet` returns `Set<string>` excluding `currentId`
    - _Requirements: 3.3_

  - [ ]* 6.2 Write property tests for reachability (Property 6)
    - **Property 6: Reachability is Exactly 2-Hop BFS**
    - **Validates: Requirements 3.3**
    - Arbitrary: `fc.record({ holds: holdsArb, startId: fc.string() })`
    - Assert reachable set is exactly 2-hop BFS closure, no more, no fewer
    - _File: `tests/pbt/holdLayout.pbt.test.js`_

- [ ] 7. Implement `inputHandler.js` — event delegation
  - [ ] 7.1 Write `attachInputHandler(wallEl, state, animator)` that attaches a single delegated `click` and `touchend` listener on `#wall`
    - Check `event.target.closest('[data-hold-id]')` — no-op if null
    - Guard: return early if `state.animating === true`
    - Guard: if hold not in `getReachableSet`, call `triggerShake(holdEl)` and return
    - Otherwise: `setState({ animating: true })` then call `animator.moveTo(holdId)`
    - _Requirements: 3.1, 3.4, 3.5, 6.2_

  - [ ]* 7.2 Write property tests for input handler (Property 7, Property 10, Property 11, Property 15)
    - **Property 7: Invalid Click Does Not Move Character**
    - **Validates: Requirements 3.4**
    - **Property 10: Restart Produces Canonical Initial State**
    - **Validates: Requirements 5.2**
    - **Property 11: Win Overlay Blocks Hold Interaction**
    - **Validates: Requirements 5.5**
    - **Property 15: Shake Animation Applied to Unreachable Holds**
    - **Validates: Requirements 4.5**
    - Arbitrary: `gameStateArb` + unreachable hold id (P7, P15); `gameStateArb` post-moves (P10); `gameStateArb` filtered to `screen === 'WIN'` (P11)
    - _File: `tests/pbt/inputHandler.pbt.test.js`_

- [ ] 8. Checkpoint — core input and rendering
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 9. Implement `animator.js` — tween-based movement
  - [ ] 9.1 Write `moveTo(targetHoldId)` async function using `requestAnimationFrame`
    - Compute `duration = lerp(300, 600, normalize(dist, MIN_HOLD_DIST, maxReachableDist))`
    - rAF loop updates character element `transform: translate(x, y)` each frame
    - After tween completes: call `setState({ currentHoldId, visitedHoldIds, animating: false })`
    - Call `particles.burst(targetHold)` on landing
    - If `targetHold.isTop`, call `setState({ screen: 'WIN' })`
    - Cancel stale animation via `cancelAnimationFrame` if `animating` is no longer true
    - _Requirements: 3.2, 3.6, 4.2, 4.3, 4.4_

  - [ ]* 9.2 Write property tests for animator (Property 8, Property 9)
    - **Property 8: Animation Duration is Linearly Proportional to Distance**
    - **Validates: Requirements 3.2**
    - **Property 9: Win Condition Triggers on Top Hold**
    - **Validates: Requirements 3.6**
    - Arbitrary P8: `fc.record({ from: holdArb, to: holdArb })`; assert duration ∈ [300, 600] ms and monotonically non-decreasing with distance
    - Arbitrary P9: `fc.record({ holds: holdsArb })` with top hold as target; assert `state.screen === 'WIN'`
    - _File: `tests/pbt/animator.pbt.test.js`_

  - [ ]* 9.3 Write unit tests for animator
    - Test `.char--climbing` class applied during animation (req 4.2)
    - Test `particles.burst` called with correct hold position after landing (req 4.3)
    - Test `.char--win` class and `#win-overlay` visible in same render cycle on win (req 4.4)
    - _File: `tests/unit/animator.test.js` (or integration)_

- [ ] 10. Implement `particles.js` — particle burst effect
  - [ ] 10.1 Write `burst(hold)` that spawns 6–8 absolutely-positioned `<div>` particle elements at `hold.x, hold.y`
    - Each particle gets a random direction and a CSS keyframe animation for fade-out over 300–600 ms
    - Remove particle elements from DOM after animation ends (use `animationend` event)
    - _Requirements: 4.3_

- [ ] 11. Wire everything together in `main.js`
  - [ ] 11.1 Write `main.js` entry point
    - Import all modules; load `characters` into `GameState` via `setState`
    - Subscribe `Renderer.render` to state changes
    - Call `generateHolds(wallWidth, wallHeight)` at session start; store in state
    - Attach click listeners for "Start", "Restart", "Ganti Karakter", "Main Lagi", "Ganti Karakter (win)"
    - Call `attachInputHandler` on `#wall`
    - Add debounced `resize` listener (150 ms): regenerate holds preserving visited state, re-render
    - Trigger initial `render(GameState)` on page load
    - _Requirements: 1.3, 1.4, 2.1, 5.1, 5.2, 5.3, 5.4_

  - [ ]* 11.2 Write integration tests for session flow
    - Test 1.3: click character → click start → assert `state.screen === 'SESSION'`
    - Test 1.4: click start without selection → assert `#selector-error` visible, screen still `'CHARACTER_SELECTOR'`
    - Test 3.1: mock animator, click reachable hold → assert `moveTo` called once
    - Test 3.5: set `animating = true`, click hold → assert `currentHoldId` unchanged
    - Test 5.1: start session → assert `#btn-restart` in DOM
    - Test 5.3: start session → assert `#btn-change-char` in DOM
    - Test 5.4: click change-character → assert `state.screen === 'CHARACTER_SELECTOR'`
    - Test 6.2: dispatch `touchend` and `click` on same hold → assert identical state transitions
    - _File: `tests/integration/session.test.js`_

  - [ ]* 11.3 Write accessibility and smoke tests
    - Test 2.1: assert `wallEl.offsetHeight >= window.innerHeight * 3`
    - Smoke test 6.3: measure `performance.now()` diff for asset loading; assert < 3000 ms
    - Smoke test 6.4: rAF counter over 1 second; assert avg ≥ 30 FPS
    - _File: `tests/integration/accessibility.test.js`_

- [ ] 12. Final checkpoint — full test suite green
  - Ensure all tests pass, ask the user if questions arise.

---

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- Each task references specific requirements for traceability
- The design specifies vanilla JS with no build step — `vitest` only runs in the test environment; the production site is served directly as static files
- Property tests use fast-check arbitraries defined as helpers (e.g., `holdArb`, `holdsArb`, `characterArb`, `gameStateArb`) shared across PBT files
- Checkpoint tasks ensure incremental validation between major phases
- All 15 correctness properties from the design are covered across the PBT tasks

---

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["2.1", "3.1"] },
    { "id": 1, "tasks": ["2.2", "3.2", "4.1"] },
    { "id": 2, "tasks": ["4.2", "4.3", "5.1", "6.1"] },
    { "id": 3, "tasks": ["5.2", "5.3", "6.2"] },
    { "id": 4, "tasks": ["5.4", "5.5", "7.1"] },
    { "id": 5, "tasks": ["5.6", "7.2", "9.1"] },
    { "id": 6, "tasks": ["9.2", "9.3", "10.1"] },
    { "id": 7, "tasks": ["11.1"] },
    { "id": 8, "tasks": ["11.2", "11.3"] }
  ]
}
```
