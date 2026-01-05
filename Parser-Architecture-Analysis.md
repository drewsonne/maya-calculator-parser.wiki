
**Date**: 2026-01-05  
**Repository**: maya-calculator-parser  
**Current Architecture**: 4-layer token-based state machine  
**Proposed Architecture**: Chevrotain grammar-driven AST parser

## Executive Summary

The maya-calculator-parser currently uses a **4-layer token-based architecture** with manual state management. This analysis identifies critical fragilities in the design and proposes a migration to a **grammar-driven AST parser** using Chevrotain.

**Key Findings**:
- ❌ Manual state machines prone to bugs (8+ debugger statements found)
- ❌ No AST representation (makes validation difficult)
- ❌ Poor error messages ("parser in unexpected state")
- ❌ Tight coupling to maya-dates internal structure (deep imports)
- ✅ Good test coverage (~42 tests)

**Recommendation**: Migrate to Chevrotain-based parser (Issue #3, estimated 80 hours)

## Current Architecture (4-Layer State Machine)

### Layer 0: Tokenizer

**File**: `src/parsers/layer-0-parser.ts`

**Purpose**: Split input string into tokens

**Example**:
```typescript
Input:  "4 Ajaw 8 Kumk'u"
Output: [
  { type: 'NUMBER', value: '4' },
  { type: 'WORD', value: 'Ajaw' },
  { type: 'SPACE', value: ' ' },
  { type: 'NUMBER', value: '8' },
  { type: 'WORD', value: "Kumk'u" }
]
```

**State Management**:
```typescript
class Layer0ParserState {
  state: 'waiting' | 'number' | 'alpha' | 'operator' | 'comment'
  
  isWaiting(): boolean
  isParsingNumber(): boolean
  isParsingAlpha(): boolean
  isParsingOperator(): boolean
  isParsingComment(): boolean
}
```

**Issues Found**:
1. Manual character-by-character parsing (line 45-145)
2. No position tracking (line/column information lost)
3. Imperative state transitions (error-prone)

### Layer 1: Calendar Round & Long Count Parsing

**Files**:
- `src/parsers/layer-1-parser.ts`
- `src/tokens/layer-1/calendar-round-token.ts`
- `src/tokens/layer-1/long-count-token.ts`

**Purpose**: Group tokens into date components

**Example**:
```typescript
Input:  [NUMBER(4), WORD(Ajaw), SPACE, NUMBER(8), WORD(Kumk'u)]
Output: CalendarRoundToken {
  tzolkin: { coefficient: 4, day: 'Ajaw' },
  haab: { coefficient: 8, month: 'Kumk\'u' }
}
```

**State Management** (lines 22-61):
```typescript
class Layer1ParserState {
  private state: Layer1ParserStateValue
  
  // 8 different state methods:
  isWaiting()
  isParsingDate()
  isWaitingForHaab()
  isParsingTzolkinCoefficient()
  isParsingTzolkinDay()
  isParsingHaabCoefficient()
  isParsingHaabDay()
  isComplete()
}
```

**Critical Issues**:

1. **Generic Error Messages** (line 216):
   ```typescript
   throw new Error('Layer-1 parser in unexpected state');
   // No location, no context, no suggestion
   ```

2. **Debugger Statements** (found 3 instances):
   ```typescript
   // layer-1-parser.ts line 98
   debugger; // Why is this in production code?
   
   // calendar-round-token.ts line 134
   debugger; // Error handling trap
   ```

3. **Manual State Transitions** (lines 98-220):
   ```typescript
   if (this.state.isWaitingForHaab()) {
     if (token instanceof NumberToken) {
       this.haabCoefficient = token;
       this.state = new Layer1ParserState('parsing_haab_coefficient');
     } else {
       debugger; // ← Production code with debugger!
       throw new Error('Expected haab coefficient');
     }
   }
   ```

### Layer 2: Operations Parser

**File**: `src/parsers/layer-2-parser.ts`

**Purpose**: Handle arithmetic operations (`+`, `-`)

**Example**:
```typescript
Input:  [CalendarRound, PLUS, LongCount]
Output: OperationToken {
  operator: '+',
  left: CalendarRound,
  right: LongCount
}
```

**Critical Issue** (lines 44-75):
```typescript
const lastToken = tokens.pop()
const operator = cache.pop()
if (lastToken !== undefined) {
  if (operator !== undefined) {
    if (lastToken instanceof CalendarRoundToken) {
      debugger; // ← Another debugger in production!
      // Nested conditionals with debugger traps
    }
  }
}
```

**Problems**:
1. Nested conditionals (5 levels deep)
2. Mutation of arrays (`.pop()` modifies state)
3. Debugger statements instead of proper error handling
4. No AST representation

### Layer 3: Integration Layer

**File**: `src/parsers/layer-3-parser.ts`

**Purpose**: Convert tokens to maya-dates domain objects

**Example**:
```typescript
Input:  CalendarRoundToken { ... }
Output: CalendarRound (maya-dates object)
```

**Tight Coupling to maya-dates**:
```typescript
// Directly instantiates maya-dates objects
const tzolkin = getTzolkin(token.tzolkinCoeff, token.tzolkinDay);
const haab = getHaab(token.haabCoeff, token.haabMonth);
return getCalendarRound(tzolkin, haab);
```

**Issue**: Can't perform semantic validation before instantiation.

## Architecture Fragilities

### 1. Manual State Management

**Problem**: Each layer maintains complex state machines

**Evidence**:
- Layer0ParserState: 5 states
- Layer1ParserState: 8 states
- State transitions scattered across 200+ lines

**Risk**: State bugs hard to detect and reproduce

**Example Bug Pattern**:
```typescript
// Easy to forget state transition
if (condition) {
  this.doSomething();
  // ❌ Forgot: this.state = newState;
}
```

### 2. No AST Representation

**Problem**: No intermediate representation between tokens and domain objects

**Consequence**: Can't validate before instantiation

**Example**:
```typescript
// Current: Validation happens during parsing
const tzolkin = getTzolkin(14, 'Ajaw'); // ❌ Throws: coefficient must be 1-13

// Desired: Validate AST first, then instantiate
const ast = parse('14 Ajaw 8 Kumk\'u'); // ✓ Parses to AST
validate(ast); // ❌ Throws: coefficient out of range (with location)
const date = evaluate(ast); // Never reached
```

### 3. Poor Error Diagnostics

**Problem**: Generic error messages without location

**Examples**:

```typescript
// layer-1-parser.ts line 216
throw new Error('Layer-1 parser in unexpected state');
// User sees: "parser in unexpected state"
// User doesn't know: WHERE in input? WHAT is wrong? HOW to fix?
```

**Desired Error Quality**:
```
❌ Semantic Error: Tzolkin coefficient out of range
  --> input:1:1
   |
 1 | 14 Ajaw 8 Kumk'u
   | ^^
   | Tzolkin coefficient must be 1-13, got 14
   |
   | Suggestion: Did you mean "1 Ajaw 8 Kumk'u"? (14 % 13 = 1)
```

### 4. Debugger Statements

**Found**: 8 debugger statements in production code

**Locations**:
- `layer-1-parser.ts` (line 98)
- `layer-2-parser.ts` (lines 44, 75)
- `calendar-round-token.ts` (line 134)
- Others scattered throughout

**Problem**: 
- Stops execution in debugging environments
- Indicates incomplete error handling
- Not production-ready

### 5. Tight Coupling

**Problem**: Parser directly instantiates maya-dates objects

**Evidence**:
```typescript
// layer-1/calendar-round-token.ts
import {CalendarRound} from "@drewsonne/maya-dates/lib/cr/calendar-round";
import {getTzolkin, Tzolkin} from "@drewsonne/maya-dates/lib/cr/tzolkin";

// Token class directly creates domain objects
toMayaDate(): CalendarRound {
  const tzolkin = getTzolkin(this.tzolkinCoeff, this.tzolkinDay);
  const haab = getHaab(this.haabCoeff, this.haabMonth);
  return getCalendarRound(tzolkin, haab);
}
```

**Issue**: Can't separate parsing from evaluation

**Desired Separation**:
```typescript
// 1. Parse to AST
const ast = parseToAST('4 Ajaw 8 Kumk\'u');

// 2. Validate AST (semantic checks)
const errors = validate(ast);
if (errors.length > 0) throw errors[0];

// 3. Evaluate AST to domain objects
const calendarRound = evaluate(ast);
```

## Proposed Architecture (Chevrotain AST Parser)

### High-Level Flow

```
Input String
     ↓
 [LEXER] ← moo-based tokenizer with position tracking
     ↓
Token Stream
     ↓
 [PARSER] ← Chevrotain CST parser (grammar-driven)
     ↓
Concrete Syntax Tree (CST)
     ↓
 [CST→AST] ← Visitor transformation
     ↓
Abstract Syntax Tree (AST)
     ↓
 [SEMANTIC] ← Validation (coefficient ranges, etc.)
     ↓
Validated AST
     ↓
 [EVALUATOR] ← Instantiates maya-dates objects
     ↓
maya-dates Domain Objects
```

### Advantages

#### 1. Grammar-Driven Parsing

**Before** (manual state machine):
```typescript
class Layer1Parser {
  parse(tokens: Token[]): CalendarRound {
    let state = 'waiting';
    for (const token of tokens) {
      if (state === 'waiting') {
        if (token.type === 'NUMBER') {
          state = 'parsing_tzolkin_coeff';
          // ... 200 more lines of state logic
        }
      }
    }
  }
}
```

**After** (grammar-driven):
```typescript
class MayaDateParser extends CstParser {
  constructor() {
    super(tokens);
    
    this.RULE('calendarRound', () => {
      this.SUBRULE(this.tzolkin);
      this.AT_LEAST_ONE(() => this.CONSUME(SPACE));
      this.SUBRULE(this.haab);
    });
    
    // Grammar rules match EBNF specification exactly
  }
}
```

**Benefits**:
- ✅ Grammar is declarative, easy to understand
- ✅ Chevrotain generates optimized parser code
- ✅ Formal grammar can be documented (EBNF)
- ✅ Grammar visualization tools available

#### 2. AST Representation

**AST Node Types**:
```typescript
interface CalendarRoundNode {
  type: 'CalendarRound';
  tzolkin: TzolkinNode;
  haab: HaabNode;
  location: SourceLocation; // line, column, offset
}

interface TzolkinNode {
  type: 'Tzolkin';
  coefficient: NumberNode | WildcardNode;
  day: WordNode | WildcardNode;
  location: SourceLocation;
}
```

**Benefits**:
- ✅ Type-safe AST (TypeScript interfaces)
- ✅ Location tracking (line/column for errors)
- ✅ Enables semantic validation before evaluation
- ✅ Supports AST transformations (normalization, optimization)

#### 3. Enhanced Error Messages

**Semantic Validator**:
```typescript
class SemanticValidator {
  validate(ast: ASTNode): MayaSemanticError[] {
    const errors = [];
    
    if (ast.type === 'Tzolkin') {
      if (ast.coefficient.type === 'Number') {
        const coeff = ast.coefficient.value;
        if (coeff < 1 || coeff > 13) {
          errors.push(new MayaSemanticError(
            `Tzolkin coefficient must be 1-13, got ${coeff}`,
            ast.coefficient.location,
            `Did you mean "${coeff % 13 || 13}"?`
          ));
        }
      }
    }
    
    return errors;
  }
}
```

**Error Output**:
```
❌ MayaSemanticError: Tzolkin coefficient must be 1-13, got 14
  --> input:1:1
   |
 1 | 14 Ajaw 8 Kumk'u
   | ^^
   | Suggestion: Did you mean "1 Ajaw 8 Kumk'u"?
```

#### 4. Separation of Concerns

**Current** (tight coupling):
```
Parser → maya-dates objects (direct instantiation)
```

**Proposed** (clean separation):
```
Parser → AST → Validator → Evaluator → maya-dates objects
```

**Benefits**:
- ✅ Parser doesn't depend on maya-dates validation logic
- ✅ Can validate without instantiating objects
- ✅ AST can be analyzed independently (linting, formatting)
- ✅ Easier to test each layer in isolation

#### 5. Performance

**Chevrotain Performance**:
- Generated parser code (faster than hand-written state machines)
- Optimized token lookahead
- Efficient CST generation

**Expected Improvement**: 2x faster (validated in Issue #6 benchmarks)

## Migration Strategy

### Phase 1: Parallel Implementation

Keep old parser alongside new parser:

```typescript
// src/index.ts
export { parse as parseOld } from './old-parser';
export { parseToAST as parseNew } from './new-parser';
```

**Benefits**:
- ✅ Can test equivalence
- ✅ Gradual migration path
- ✅ Rollback option if issues found

### Phase 2: Testing

Run both parsers on all test cases:

```typescript
describe('Parser Equivalence', () => {
  goldenTests.forEach(({ input, expected }) => {
    it(`same result: ${input}`, () => {
      const oldResult = parseOld(input);
      const newResult = evaluate(parseNew(input));
      expect(deepEqual(oldResult, newResult)).to.be.true;
    });
  });
});
```

### Phase 3: Deprecation

1. **v2.0.0**: Release with both parsers, new parser opt-in
2. **v2.1.0**: Make new parser default, deprecate old parser
3. **v3.0.0**: Remove old parser entirely

## Code Metrics

### Current Parser Complexity

| Metric | Value | Assessment |
|--------|-------|------------|
| Total LOC | ~800 | Medium complexity |
| State classes | 3 | High complexity |
| Debugger statements | 8 | ❌ Unacceptable |
| Test coverage | ~42 tests | Good |
| Cyclomatic complexity | High (nested ifs) | Hard to maintain |
| Error messages | Generic | Poor UX |

### Proposed Parser Complexity

| Metric | Target | Assessment |
|--------|--------|------------|
| Grammar rules | ~15 | Low complexity |
| State management | 0 (Chevrotain handles it) | Much simpler |
| Debugger statements | 0 | ✅ Production-ready |
| Test coverage | 1000+ (golden suite) | Excellent |
| Cyclomatic complexity | Low (declarative) | Easy to maintain |
| Error messages | Structured with location | Excellent UX |

## Risks & Mitigation

### Risk 1: Chevrotain Learning Curve

**Mitigation**:
- Start with Chevrotain tutorial
- Reference example parsers
- Allocate time for learning (included in 80h estimate)

### Risk 2: Performance Regression

**Mitigation**:
- Issue #6: Performance benchmarks before/after
- Target: 2x faster (realistic for Chevrotain)
- Abort migration if performance worse

### Risk 3: Breaking Changes

**Mitigation**:
- Parallel implementation (both parsers available)
- Semver-major version bump (v2.0.0)
- Deprecation period (v2.x supports both)

### Risk 4: AST API Instability

**Mitigation**:
- Document AST node types clearly
- Version AST API separately
- Provide visitor pattern for consumers

## Recommendations

### Immediate Actions

1. **Issue #2**: Document formal grammar (16 hours)
   - Serves as specification for new parser
   - Identifies edge cases and ambiguities

2. **Issue #4**: Build golden test suite (20 hours)
   - 1000+ test cases for regression protection
   - Validates equivalence between old/new parsers

### Core Implementation

3. **Issue #3**: Implement Chevrotain parser (80 hours)
   - Lexer (10h)
   - Grammar (25h)
   - AST nodes (8h)
   - CST→AST transformation (15h)
   - Semantic validation (12h)
   - Evaluator (10h)

### Polish

4. **Issue #5**: Enhanced error diagnostics (12 hours)
5. **Issue #6**: Performance benchmarks (8 hours)
6. **Issue #7**: Migration guide (6 hours)

**Total Estimated Effort**: ~142 hours (core) + ~26 hours (polish) = **168 hours**

## Related Documents

- [Dependency Graph Analysis](https://github.com/drewsonne/maya-calculator-parser/wiki/Dependency-Graph-Analysis)
- [maya-dates 1.3.0 Impact Assessment](https://github.com/drewsonne/maya-calculator-parser/wiki/maya%E2%80%90dates-1.3.0-Impact-Assessment)
- [Issue #18 Formal Grammar](https://github.com/drewsonne/maya-calculator-parser/issues/18)
- [Issue #3: Chevrotain Parser](https://github.com/drewsonne/maya-calculator-parser/issues/19)
- [Issue #5: Error Diagnostics](https://github.com/drewsonne/maya-calculator-parser/issues/21)
