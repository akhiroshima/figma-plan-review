# Review Sub-Checks

Expanded checks for Phase A.3. Only load this during a review.

## Component Selection

- Search at least 2 query variations per element (by function AND by visual name)
- Check variant list, boolean properties, and instance swap slots on every match
- If a component covers 70%+ of the need, use it — don't rebuild from primitives
- If detaching: verify the change can't be done via properties first
- If building custom: document what you searched and why nothing worked

## Variable Binding

- Colors: check semantic variables first (surface-primary), then primitives (blue-500)
- Spacing: check the file's spacing convention (t-shirt sizes vs pixel multiples)
- Typography: check text styles or type variables — don't mix hierarchy levels
- Radius, shadows, borders: check for tokens before hardcoding
- If the file uses modes (light/dark): bind to the variable, never the resolved value

## Structure

- Auto layout over absolute positioning unless there's a specific reason
- FILL sizing set AFTER parenting (Figma API requirement)
- resize() called BEFORE setting sizing modes (it resets them)
- Nesting depth over 5 levels needs justification
- For modifications: targeted edits over frame replacement — preserve bindings,
  prototype connections, comments, and dev resources

## Efficiency

- Batch related node creation into single use_figma calls
- Always return and reuse node IDs from creation calls
- Parents before children, fonts loaded before text content set
- One well-structured call beats three small sequential ones
