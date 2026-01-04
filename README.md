# Expense Tracker MCP Server

A FastMCP-based expense tracking server with comprehensive category management.

## Features

- Add, list, and delete expenses
- Categorize expenses with main categories and subcategories
- Summarize expenses by date range and category
- SQLite database for persistent storage
- 20 main categories with detailed subcategories

## Installation

```bash
# Install dependencies
uv sync

# Run the server
uv run main.py
```

## Usage

The server runs on `http://0.0.0.0:8000` by default.

### Available Tools

1. **add_expense** - Add a new expense
2. **list_expenses** - List expenses in a date range
3. **summarize** - Get expense summaries by category
4. **delete_expense** - Delete an expense by ID

### Available Resources

- **expense:///categories** - Get all available categories and subcategories

## Testing

Test the server using MCP Inspector:
```bash
npx @modelcontextprotocol/inspector uv run main.py
```

## Categories

The system includes 20 main categories:
- Food
- Transport
- Housing
- Utilities
- Health
- Education
- Family & Kids
- Entertainment
- Shopping
- Subscriptions
- Personal Care
- Gifts & Donations
- Finance & Fees
- Business
- Travel
- Home
- Pet
- Taxes
- Investments
- Miscellaneous

Each category has multiple subcategories for detailed tracking.

## Database

Expenses are stored in a SQLite database located at your system's temp directory.
The database includes:
- Expense ID
- Date (YYYY-MM-DD)
- Amount
- Category
- Subcategory
- Note

## License

MIT
