---
name: refactor
description: "Refactor existing code to improve structure, maintainability, and adherence to project patterns. Focus on minimal-change surgical improvements."
---

# Refactor

## Primary Directive

Your goal is to refactor existing code in `${input:TargetFileOrModule}` to improve its structure, readability, and maintainability while strictly following AGENTS.md coding guidelines. All refactoring must be surgical, minimal-change, and preserve existing functionality.

## Execution Context

This skill operates in AI-to-AI mode. All instructions must be interpreted literally and executed systematically. Refactoring must never introduce breaking changes unless explicitly authorized.

## Core Principles

- **Surgical**: Change only what must be changed
- **Minimal**: Smallest possible diff
- **Safe**: Preserve all existing behavior
- **Pattern-compliant**: Match AGENTS.md patterns
- **Tested**: All existing tests must pass

## Refactoring Checklist

Before starting any refactor:

- [ ] Read the file end-to-end
- [ ] Read all files that call this code
- [ ] Read relevant tests
- [ ] Identify the specific issue to address
- [ ] Confirm no breaking changes will be introduced

## Common Refactoring Patterns

### 1. Extract Function

**When**: A function is too long (>50 lines) or has clear sub-responsibilities
**Action**:

1. Identify cohesive code blocks
2. Extract to separate functions with descriptive names
3. Ensure extracted functions are pure where possible
4. Update callers

**Example**:

```typescript
// Before
function processNote(note) {
	// ... 20 lines of validation
	// ... 15 lines of transformation
	// ... 10 lines of saving
}

// After
function validateNote(note) {
	/* ... */
}
function transformNote(note) {
	/* ... */
}
function saveNote(note) {
	/* ... */
}

function processNote(note) {
	validateNote(note);
	const transformed = transformNote(note);
	return saveNote(transformed);
}
```

### 2. Rename for Clarity

**When**: Variable/function names are unclear or misleading
**Action**:

1. Identify all usages with grep
2. Rename in all files simultaneously
3. Verify no meaning is lost

**Constraints**:

- Only rename when meaning is unclear from context
- Prefer short names when meaning is clear
- Match existing naming conventions

### 3. Remove Dead Code

**When**: Code is unused (no callers, no exports)
**Action**:

1. Verify with grep that symbol has no references
2. Check it's not part of a public API
3. Remove completely (no commented-out code)

**Never remove**:

- Code with `_unused` or `// TODO` comments (intentionally kept)
- Exported symbols (may be used externally)

### 4. Simplify Logic

**When**: Complex conditionals, nested loops, or redundant operations
**Action**:

1. Extract complex conditions to named variables
2. Flatten nested structures
3. Remove redundant operations
4. Preserve exact logic behavior

**Example**:

```typescript
// Before
if ((user.isActive && user.hasPermission) || (user.isAdmin && !user.isBanned)) {
	// ...
}

// After
const canAccess = user.isActive && user.hasPermission;
const isAdminAllowed = user.isAdmin && !user.isBanned;

if (canAccess || isAdminAllowed) {
	// ...
}
```

### 5. Apply Consistent Style

**When**: Code doesn't match existing patterns
**Action**:

1. Identify the existing pattern with grep
2. Apply the same pattern to target code
3. Match indentation, naming, error handling

**Common patterns to check**:

- Error handling (try/catch vs Result types)
- Async/await vs Promises
- Import ordering
- Type annotations

### 6. Extract Configuration

**When**: Magic values or strings appear multiple times
**Action**:

1. Identify all occurrences with grep
2. Extract to constants at appropriate scope
3. Name constants descriptively

**Example**:

```typescript
// Before
if (status === "active") {
	/* ... */
}
if (status === "pending") {
	/* ... */
}

// After
const NOTE_STATUS = {
	ACTIVE: "active",
	PENDING: "pending",
	ARCHIVED: "archived",
} as const;

if (status === NOTE_STATUS.ACTIVE) {
	/* ... */
}
```

### 7. Improve Type Safety

**When**: TypeScript code has `any` or weak types
**Action**:

1. Infer proper types from usage
2. Create specific types/interfaces
3. Add type guards where needed
4. Preserve runtime behavior

**Example**:

```typescript
// Before
function process(data: any) {
	return data.value;
}

// After
interface NoteData {
	id: string;
	value: string;
	createdAt: Date;
}

function process(data: NoteData) {
	return data.value;
}
```

## Refactoring Workflow

1. **Analyze**: Read target code and dependencies
2. **Plan**: Identify specific refactoring needed
3. **Test**: Run existing tests to establish baseline
4. **Refactor**: Make minimal, surgical changes
5. **Verify**: Run tests after each change
6. **Review**: Check diff for unintended changes

## Anti-Patterns to Avoid

- **Over-engineering**: Don't add abstraction prematurely
- **Breaking changes**: Never change public API behavior
- **Style-only changes**: Don't refactor just for aesthetics
- **Large refactors**: Break into small, safe steps
- **Untested refactors**: Always verify with tests

## AGENTS.md Compliance

All refactoring must follow AGENTS.md constraints:

- **Change minimally**: Don't touch what wasn't asked
- **Match existing style**: Indentation, naming, error handling
- **Preserve behavior**: Exactly the same inputs produce same outputs
- **Respect explicit constraints**: Follow all CON-XXX items

## Tool Usage

- `grep`: Find all usages of a symbol
- `read_file`: Read the target file and callers
- `bash`: Run tests and linters
- `edit`: Make surgical changes

## Output Requirements

- **Edit files directly**: Don't describe changes, make them
- **One change at a time**: Small, verifiable steps
- **Verify each step**: Tests must pass after each edit
- **Clear commit messages**: `refactor(component): description`

## When NOT to Refactor

- During active feature development (unless blocking)
- Without test coverage
- Close to deadlines
- When the code works and is maintainable
- If the refactor is larger than the original code

## Integration with Other Skills

- Use `coding-guidelines` to verify style compliance
- Use `verify-implementation` to validate refactoring
- Use `grill-me` to assess refactoring approach
