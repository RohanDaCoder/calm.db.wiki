# Installation

To integrate calm.db into your Node.js project, follow these straightforward steps:

## Prerequisites

Ensure that Node.js and npm (Node Package Manager) are installed on your system. You can download them from [nodejs.org](https://nodejs.org/).

## Installation Steps

1. **Open your terminal or command prompt.**

2. **Navigate to your project directory.**

3. **Install calm.db using npm:**

   ```bash
   npm install calm.db
   ```

   This command installs calm.db and adds it to your project's dependencies.

## Example Usage

Once installed, you can begin using calm.db in your Node.js application. Here's a quick example to get you started:

```javascript
const Database = require('calm.db');

// Initialize calm.db with a file path
const db = new Database('data/db.json');

// Set a key-value pair
async function exampleUsage() {
  try {
    await db.set('key1', 'value1');
    const value = await db.get('key1');
    console.log('Retrieved value:', value); // Output: 'value1'
  } catch (error) {
    console.error('Error:', error.message);
  }
}

exampleUsage();
```

This example demonstrates setting a key-value pair (`'key1': 'value1'`) and retrieving the value using calm.db.

## Next Steps

- Explore the [Usage](link-to-usage-page) page for detailed instructions on using calm.db.
- Check out the [API Reference](link-to-api-reference) for a comprehensive list of methods and their usage.