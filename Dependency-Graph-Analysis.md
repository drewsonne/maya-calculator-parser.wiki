**Date**: 2026-01-05  
**Repositories Analyzed**: maya-dates, maya-calculator-parser, maya-calculator  
**Analysis Type**: Static dependency mapping

## Executive Summary

The Maya calendar ecosystem consists of three repositories with the following dependency structure:

```
maya-dates (core library)
    ↑
    └── maya-calculator-parser (parsing library)
            ↑
            └── (used by) maya-calculator (web app)

maya-calculator (standalone web app)
    - Does NOT depend on maya-dates
    - Embeds own date implementation
```

**Key Finding**: maya-calculator-parser depends on maya-dates via **deep imports** (bypassing public API), while maya-calculator is completely independent with its own embedded date logic.

## Repository Overview

### maya-dates (Core Domain Library)

**Location**: https://github.com/drewsonne/maya-dates  
**Type**: npm package (`@drewsonne/maya-dates`)  
**Current Version**: 1.3.0 (as of 2026-01-05)  
**Purpose**: Official TypeScript implementation of Maya calendar system

**Key Exports**:
```typescript
// Calendar Round components
export { CalendarRound, getCalendarRound, origin } from './cr/calendar-round';
export { Tzolkin, getTzolkin } from './cr/tzolkin';
export { Haab, getHaab } from './cr/haab';

// Long Count
export { LongCount } from './lc/long-count';

// Utilities
export { Wildcard } from './wildcard';
export { CalendarRoundFactory } from './factory/calendar-round';
export { LongCountFactory } from './factory/long-count';
```

**Package Exports** (package.json):
```json
{
  "exports": {
    ".": "./lib/index.js",
    "./lib/*": "./lib/*.js"
  }
}
```

Note: `./lib/*` export enables deep imports (but this is non-standard practice).

### maya-calculator-parser (Parsing Library)

**Location**: https://github.com/drewsonne/maya-calculator-parser  
**Type**: npm package (parsing library for Maya date strings)  
**Purpose**: Parse text representations of Maya dates into maya-dates objects

**Dependencies**:
```json
{
  "dependencies": {
    "@drewsonne/maya-dates": "^1.2.0"
  }
}
```

**Import Pattern** (PROBLEM):
```typescript
// ❌ Deep imports (bypasses public API)
import {CalendarRound} from "@drewsonne/maya-dates/lib/cr/calendar-round";
import LongCount from "@drewsonne/maya-dates/lib/lc/long-count";
import {Wildcard} from "@drewsonne/maya-dates/lib/wildcard";
import CalendarRoundFactory from "@drewsonne/maya-dates/lib/factory/calendar-round";
```

**Files with Deep Imports**:
1. `src/tokens/layer-1/calendar-round-token.ts` (lines 7-12): 6 deep imports
2. `src/tokens/layer-1/long-count-token.ts` (lines 6-7): 2 deep imports
3. `src/__tests__/layer-1-tokens.spec.ts` (lines 9-12): 4 deep imports

**Total Deep Imports**: 12 occurrences across 3 files

### maya-calculator (Web Application)

**Location**: https://github.com/drewsonne/maya-calculator  
**Type**: React/TypeScript web application  
**Purpose**: Interactive Maya calendar calculator UI

**Dependencies**: ❌ Does NOT depend on maya-dates

**Architecture**: Standalone implementation
- Embeds own date logic in `src/cr/` and `src/lc/`
- Implements own `Tzolkin`, `Haab`, `LongCount` classes
- Uses maya-calculator-parser for parsing user input

## Dependency Flow

### Current State (Detailed)

```
┌─────────────────────────────────────────────────────────────┐
│ maya-dates (npm: @drewsonne/maya-dates@1.3.0)              │
│                                                             │
│ Exports:                                                    │
│  - Public API: src/index.ts (barrel export)                │
│  - Deep exports: lib/**/* (via package.json exports map)   │
└─────────────────────────────────────────────────────────────┘
                        ↑
                        │ (deep imports via lib/*)
                        │
┌─────────────────────────────────────────────────────────────┐
│ maya-calculator-parser                                      │
│                                                             │
│ Imports from maya-dates:                                    │
│  - CalendarRound, getCalendarRound, origin                 │
│  - getTzolkin, Tzolkin, getHaab, Haab                      │
│  - coefficientParser, getTzolkinDay, getHaabMonth          │
│  - LongCount, Wildcard, CalendarRoundFactory               │
│                                                             │
│ Parser Architecture:                                        │
│  - Layer 0: Tokenizer (splits input into tokens)           │
│  - Layer 1: Calendar Round parser                          │
│  - Layer 2: Operations parser (+/-)                        │
│  - Layer 3: Integration layer                              │
└─────────────────────────────────────────────────────────────┘
                        ↑
                        │ (parser used for input)
                        │
┌─────────────────────────────────────────────────────────────┐
│ maya-calculator (React app)                                 │
│                                                             │
│ Dependencies: NONE on maya-dates                            │
│                                                             │
│ Own implementation:                                         │
│  - src/cr/* (Calendar Round logic)                         │
│  - src/lc/* (Long Count logic)                             │
│  - Uses maya-calculator-parser for string parsing          │
└─────────────────────────────────────────────────────────────┘
```

### Desired State (After Refactor)

```
┌─────────────────────────────────────────────────────────────┐
│ maya-dates (npm: @drewsonne/maya-dates@>=1.3.0)            │
│                                                             │
│ Exports:                                                    │
│  - Public API ONLY: src/index.ts (barrel export)           │
│  - Deep exports REMOVED from package.json                  │
└─────────────────────────────────────────────────────────────┘
                        ↑
                        │ (barrel imports only)
                        │
┌─────────────────────────────────────────────────────────────┐
│ maya-calculator-parser (v2.0.0)                             │
│                                                             │
│ Import pattern:                                             │
│  import { CalendarRound, LongCount, ...                    │
│  } from '@drewsonne/maya-dates';                           │
│                                                             │
│ Parser Architecture (NEW):                                  │
│  - Chevrotain grammar-driven parser                        │
│  - AST-based architecture                                  │
│  - Enhanced error diagnostics                              │
└─────────────────────────────────────────────────────────────┘
                        ↑
                        │
┌─────────────────────────────────────────────────────────────┐
│ maya-calculator (React app)                                 │
│                                                             │
│ Option A (Consolidated):                                    │
│  - Migrate to maya-dates dependency                        │
│  - Remove embedded date logic                              │
│                                                             │
│ Option B (Standalone):                                      │
│  - Keep embedded implementation                            │
│  - Document divergence explicitly                          │
└─────────────────────────────────────────────────────────────┘
```

## Deep Import Analysis

### What Are Deep Imports?

**Standard (Barrel) Import**:
```typescript
import { CalendarRound } from '@drewsonne/maya-dates';
```
- Uses public API defined in `src/index.ts`
- Package controls what's exported
- Breaking changes are semver-major

**Deep Import** (Current):
```typescript
import { CalendarRound } from '@drewsonne/maya-dates/lib/cr/calendar-round';
```
- Bypasses public API
- Depends on internal file structure
- Fragile: breaks if files move/rename

### Why Deep Imports Are Problematic

1. **Fragility**: Couples to internal file structure
   ```typescript
   // If maya-dates renames file:
   // lib/cr/calendar-round.ts → lib/cr/CalendarRound.ts
   // Parser breaks immediately
   ```

2. **Bundle Size**: May pull in unused code
   ```typescript
   // Deep import might include transitive dependencies
   // that barrel export would tree-shake away
   ```

3. **API Contract Violation**: Not officially supported
   ```typescript
   // package.json exports "./lib/*" but this is non-standard
   // Most packages only export "."
   ```

4. **Semver Confusion**: Breaking changes unclear
   ```typescript
   // If maya-dates removes "./lib/*" export:
   // - Is it semver-major? (breaking for parser)
   // - Or semver-minor? (internal change)
   ```

### Migration Path

**Issue #1**: Migrate all 12 deep imports to barrel imports

```typescript
// Before (3 files, 12 imports)
import {CalendarRound} from "@drewsonne/maya-dates/lib/cr/calendar-round";
import {getTzolkin, Tzolkin} from "@drewsonne/maya-dates/lib/cr/tzolkin";
import {getHaab, Haab} from "@drewsonne/maya-dates/lib/cr/haab";
import {coefficientParser as _} from "@drewsonne/maya-dates/lib/cr/component/coefficient";
import {getTzolkinDay} from "@drewsonne/maya-dates/lib/cr/component/tzolkinDay";
import {getHaabMonth} from "@drewsonne/maya-dates/lib/cr/component/haabMonth";

// After (1 import statement)
import {
  CalendarRound, getCalendarRound, origin,
  getTzolkin, Tzolkin,
  getHaab, Haab,
  coefficientParser,
  getTzolkinDay,
  getHaabMonth
} from '@drewsonne/maya-dates';
```

**Benefits**:
- ✅ Future-proof against maya-dates refactors
- ✅ Better bundle optimization (tree-shaking)
- ✅ Clear API contract
- ✅ Follows npm best practices

## Version Compatibility

### Current Compatibility

| maya-dates Version | Parser Compatibility | Notes |
|-------------------|---------------------|-------|
| 1.0.x - 1.2.x | ✓ Works (deep imports) | Fragile, depends on exports map |
| 1.3.x | ✓ Works (barrel exports) | All symbols exported |
| 2.x | ❓ Unknown | Would require testing |

### Recommended Version Range

After migration (Issue #1 + #12):

```json
{
  "dependencies": {
    "@drewsonne/maya-dates": "^1.3.0"
  }
}
```

**Interpretation**: Compatible with 1.3.x, 1.4.x, ..., 1.999.x, but not 2.x

## Calculator Consolidation Analysis

See [Issue #8](../../issues/maya-calculator/08-calculator-consolidation.md) for detailed analysis.

### Current Divergence

maya-calculator implements its own:
- `Tzolkin` class (in `src/cr/tzolkin.ts`)
- `Haab` class (in `src/cr/haab.ts`)
- `LongCount` class (in `src/lc/long-count.ts`)
- Calendar arithmetic operations
- Date validation

This is **completely separate** from maya-dates implementation.

### Consolidation Pros/Cons

**Pros of Consolidation**:
- Single source of truth
- Bug fixes benefit all projects
- Consistent behavior across ecosystem

**Cons of Consolidation**:
- Calculator bundle size increases
- Migration effort (40-80 hours estimated)
- New dependency to manage

**Recommendation**: Requires detailed analysis (Issue #8) before deciding.

## Dependency Upgrade Impact

### If maya-dates Adds Breaking Change

**Scenario**: maya-dates 2.0.0 removes `./lib/*` export

**Impact on Parser**:
- ❌ Deep imports break immediately
- ✅ Barrel imports unaffected (if symbols still exported)

**Mitigation**:
- Migrate to barrel imports first (Issue #1)
- Pin to `^1.3.0` range (Issue #12)
- CI tests against multiple maya-dates versions

### If maya-dates Adds New Feature

**Scenario**: maya-dates 1.4.0 adds `DistanceNumber` calculations

**Impact on Parser**:
- ✅ No impact (parser doesn't use it)
- ✓ Users can upgrade maya-dates independently
- ✓ Parser remains compatible (semver-minor)

## Recommendations

### Immediate Actions

1. **Issue #1**: Migrate parser deep imports to barrel imports (8 hours)
2. **Issue #12**: Update maya-dates dependency to `^1.3.0` (2 hours)

### Strategic Decisions

3. **Issue #8**: Analyze calculator consolidation (12 hours analysis)
   - Measure bundle size impact
   - Estimate migration effort
   - Make consolidate/standalone decision

### Long-term Architecture

4. **Establish API Contract**: Document which maya-dates symbols parser depends on
5. **Version Testing**: CI matrix tests parser against multiple maya-dates versions
6. **Deprecation Policy**: If maya-dates removes features, provide migration period

## Related Documents

- [Parser Architecture Analysis](https://github.com/drewsonne/maya-calculator-parser/wiki/Parser-Architecture-Analysis)
- [maya-dates 1.3.0 Impact Assessment](https://github.com/drewsonne/maya-calculator-parser/wiki/maya%E2%80%90dates-1.3.0-Impact-Assessment)
- [Issue #18: Migrate Deep Imports](https://github.com/drewsonne/maya-calculator-parser/issues/17)
- [Issue #8: Calculator Consolidation](https://github.com/drewsonne/maya-calculator/issues/27)
- [Issue #27: Dependency Range Update](https://github.com/drewsonne/maya-calculator-parser/issues/27)
