---
title: Test
deprecated: false
hidden: false
metadata:
  robots: index
---
# MDX Examples

This page demonstrates various MDX features and how they can be used.

## Basic Markdown

```markdown
# Heading 1

## Heading 2

This is a paragraph with **bold** text and *italic* text.

- List item 1
- List item 2

1. Ordered list item 1
2. Ordered list item 2

```

## Embedded React Components

MDX allows you to embed React components directly within your markdown.

```jsx
import React from 'react';

function MyButton({ children }) {
  return <button style={{ padding: '10px 20px', borderRadius: '5px', border: 'none', background: '#007bff', color: 'white', cursor: 'pointer' }}>{children}</button>;
}

<MyButton>Click Me!</MyButton>

```

## Props and Children

You can pass props to your components and render children.

```jsx
import React from 'react';

function Card({ title, children }) {
  return (
    <div style={{ border: '1px solid #ccc', padding: '15px', borderRadius: '8px', marginBottom: '10px' }}>
      <h3>{title}</h3>
      {children}
    </div>
  );
}

<Card title="My First Card">
  <p>This is the content of the card.</p>
</Card>

<Card title="Another Card">
  <ul>
    <li>Item A</li>
    <li>Item B</li>
  </ul>
</Card>

```

## Shortcodes / Custom Components

Using the provided custom components templates, we can create more structured content.

### Accordion Example

```jsx
<Accordion title="What is MDX?" icon="question-circle">
  MDX allows you to write JSX in your Markdown documents.
</Accordion>

```

### Cards Example

```jsx
<Cards columns={2}>
  <Card title="Feature A" href="/docs/feature-a" icon="lightbulb">
    Learn about Feature A.
  </Card>
  <Card title="Feature B" href="/docs/feature-b" icon="cogs">
    Discover Feature B.
  </Card>
</Cards>

```

### Columns Example

```jsx
<Columns layout="auto">
  <Column>
    ### Left Column
    <p>Content for the left column.</p>
  </Column>
  <Column>
    ### Right Column
    <p>Content for the right column.</p>
  </Column>
</Columns>

```

### Tabs Example

```jsx
<Tabs>
  <Tab title="Tab 1">
    Content for Tab 1.
  </Tab>
  <Tab title="Tab 2">
    Content for Tab 2.
  </Tab>
</Tabs>

```

## Code Blocks with Syntax Highlighting

```javascript
// JavaScript example
const greet = (name) => {
  console.log(`Hello, ${name}!`);
};

greet('World');

```

```python
# Python example
def factorial(n):
    if n == 0:
        return 1
    else:
        return n * factorial(n-1)

print(factorial(5))

```

## Frontmatter

MDX often supports frontmatter for metadata (though this is typically handled by the build system, not directly rendered by MDX).

```markdown
---
title: My MDX Page
description: An example of MDX features
author: AI Assistant
---

```

This is just a basic overview of what's possible with MDX. The real power comes from combining Markdown's simplicity with React's component model.