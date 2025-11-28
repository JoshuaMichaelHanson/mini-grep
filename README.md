# minigrep

A command-line text search tool written in Rust that searches for text patterns in files.

## Features

- Case-sensitive text search
- Case-insensitive text search
- Simple and fast file content searching

## Installation

Make sure you have [Rust](https://www.rust-lang.org/tools/install) installed on your system.

Clone this repository and build the project:

```bash
cargo build --release
```

## Usage

Search for a text pattern in a file:

```bash
cargo run <search_query> <file_path>
```

### Example

```bash
cargo run nobody poem.txt
```

This will search for the word "nobody" in the `poem.txt` file and display all matching lines.

## Project Structure

- `src/main.rs` - Entry point and command-line argument handling
- `src/lib.rs` - Core search functionality and configuration
- `poem.txt` - Sample text file for testing

## Running Tests

Run the test suite with:

```bash
cargo test
```

## Requirements

- Rust 2024 edition or later
