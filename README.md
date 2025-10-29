# Inventory Management TUI

A simple Terminal User Interface (TUI) application for managing inventory items, built with Go and the [tview](https://github.com/rivo/tview) library.

Based on the tutorial from [BekBrase YouTube channel](https://www.youtube.com/watch?v=aiWOTYiIzyE&t=102s).

## Features

- Add new inventory items with name and stock quantity
- Delete items by ID
- View all inventory items in real-time
- Persistent storage using JSON file
- Clean split-screen TUI interface

## Prerequisites

- Go 1.25.3 or higher

## Installation

1. Clone or download this repository:
```bash
cd inventory-tui
```

2. Install dependencies:
```bash
go mod download
```

## Running the Application

Execute the application with:

```bash
go run main.go
```

## Usage

The application displays a split-screen interface:

- **Left Panel**: Shows all inventory items with their stock levels
- **Right Panel**: Form for managing inventory

### Adding an Item

1. Enter the item name in the "Item Name" field
2. Enter the stock quantity in the "Stock" field
3. Click the "Add Item" button (or press Enter)
4. The item will appear in the inventory list

### Deleting an Item

1. Note the ID number (shown in brackets) of the item you want to delete
2. Enter the ID in the "Item ID to delete" field
3. Click the "Delete Item" button
4. The item will be removed from the inventory

### Exiting

Click the "Exit" button to close the application.

## Data Storage

Inventory data is automatically saved to `inventory.json` in the same directory as the application. This file is created automatically on first use and persists between sessions.

## Project Structure

```
inventory-tui/
├── main.go          # Main application code
├── go.mod           # Go module dependencies
├── go.sum           # Dependency checksums
└── inventory.json   # Inventory data (created at runtime)
```

## Building

To build a standalone executable:

```bash
go build -o inventory main.go
```

Then run:

```bash
./inventory
```

## License

This project is based on educational content from BekBrase's YouTube tutorial.
