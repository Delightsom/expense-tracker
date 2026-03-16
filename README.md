# Expense Tracker

A modern, professional expense tracking application built with Next.js 14, TypeScript, and Tailwind CSS.

## Features

- ✅ Add, edit, and delete expenses
- ✅ Categorize expenses (Food, Transportation, Entertainment, Shopping, Bills, Other)
- ✅ Dashboard with spending summaries and analytics
- ✅ Visual charts showing spending by category
- ✅ Filter expenses by date range and category
- ✅ Search functionality
- ✅ Export expenses to CSV
- ✅ Responsive design for mobile and desktop
- ✅ Data persistence using localStorage
- ✅ Form validation
- ✅ Modern, clean UI

## Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Charts**: Recharts
- **Icons**: Lucide React
- **Date Handling**: date-fns

## Getting Started

### Prerequisites

- Node.js 18 or higher
- npm or yarn

### Installation

1. Navigate to the project directory:
```bash
cd expense-tracker
```

2. Install dependencies:
```bash
npm install
```

3. Run the development server:
```bash
npm run dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

## Usage

### Adding an Expense

1. Navigate to the Dashboard tab
2. Fill in the expense form with:
   - Date
   - Amount
   - Category
   - Description
3. Click "Add Expense"

### Viewing Expenses

- **Dashboard**: View summary cards, spending charts, and category breakdown
- **All Expenses**: View complete list of expenses with filtering options

### Filtering Expenses

1. Go to "All Expenses" tab
2. Use the filters:
   - Search by description
   - Filter by category
   - Select date range
3. Export filtered results to CSV

### Editing an Expense

1. Click the edit icon (pencil) on any expense
2. Modify the details
3. Click "Update Expense"

### Deleting an Expense

1. Click the delete icon (trash) on any expense
2. Confirm the deletion

### Exporting Data

1. Apply desired filters (optional)
2. Click "Export to CSV" button
3. File will download with current date in filename

## Project Structure

```
expense-tracker/
├── app/
│   ├── layout.tsx          # Root layout
│   ├── page.tsx            # Main page component
│   └── globals.css         # Global styles
├── components/
│   ├── Dashboard.tsx       # Dashboard with charts
│   ├── ExpenseForm.tsx     # Form for adding/editing
│   ├── ExpenseList.tsx     # List with filtering
│   └── Header.tsx          # Navigation header
├── types/
│   └── expense.ts          # TypeScript types
├── utils/
│   └── expenseUtils.ts     # Helper functions
└── public/                 # Static assets
```

## Building for Production

```bash
npm run build
npm start
```

## Features in Detail

### Dashboard
- Total spending across all time
- Current month spending
- Top spending category
- Pie chart of spending by category
- Category breakdown with percentages

### Expense Management
- Add expenses with validation
- Edit existing expenses
- Delete with confirmation
- Real-time updates

### Filtering & Search
- Full-text search on descriptions
- Category filtering
- Date range filtering
- Combined filters work together

### Data Export
- Export to CSV format
- Respects current filters
- Includes all expense details

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

MIT

## Support

For issues or questions, please open an issue in the GitHub repository.
