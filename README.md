# Go-Reloaded

A Go command-line text processing utility that reads an input text file, applies formatting and numeric transformation rules, and writes the cleaned output to a target file.

## Overview

Raw text inputs often contain inline formatting directives, inconsistent punctuation spacing, misplaced quotes, or incorrect indefinite articles. Go-Reloaded automates text normalization through a deterministic pipeline of tokenization, modifier application, article correction, and text reconstruction.

It was built to practice Go file I/O, string tokenization, parsing logic, and rule-based text transformation using only the Go standard library.

## Features

- **Numeric Base Conversion:** Converts the preceding hexadecimal (`(hex)`) or binary (`(bin)`) token to decimal.
- **Word Case Transformations:** Supports single-word and multi-word modifiers—`(up)`, `(low)`, `(cap)` and `(up, n)`, `(low, n)`, `(cap, n)`.
- **Punctuation Normalization:** Attaches punctuation marks (`.`, `,`, `!`, `?`, `:`, `;`) to the preceding word with proper spacing, while keeping grouped marks such as `...` and `!?` intact.
- **Apostrophe Spacing:** Removes stray interior spaces inside `'...'` quoted phrases.
- **Indefinite Article Correction:** Automatically updates `a` / `A` to `an` / `An` before words starting with a vowel (`a`, `e`, `i`, `o`, `u`) or `h`.

## Technology Stack

- Language: Go (standard library only, `go 1.17+`)
- Framework: None (CLI utility)
- Database: None (file-based input/output)
- Testing tools: Go `testing` package

## Project Structure

```text
go-reloaded/
├── go.mod                   # Go module definition
├── go-reloaded.go           # Tokenizer, modifier engine, article fixer & text rebuilder
├── reloaded-uni-test.go     # Unit tests for tokenization, modifiers, articles & punctuation
├── sample.txt               # Example input text file
├── result.txt               # Example generated output file
└── README.md                # Project documentation
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/Aocheg/go-reloaded.git
   cd go-reloaded
   ```
2. Verify Go is installed:
   ```bash
   go version
   ```
   No external packages are required.

## Running the Application

Run the utility by providing an input file path and an output file path:

```bash
go run . input.txt output.txt
```

To test with the included `sample.txt`:

```bash
go run . sample.txt result.txt
```

## Usage

Given an input file (`sample.txt`) containing inline directives and spacing issues:

```text
it (cap) was the best of times, it was the worst of times (up) , ...
```

Running `go run . sample.txt result.txt` writes the transformed text to `result.txt`:

```text
It was the best of times, it was the worst of TIMES, ...
```

## Testing

Unit test functions covering `Capitalize`, `FixAAn`, `ApplyModifiers`, `Tokenize`, and `Rebuild` are written in `reloaded-uni-test.go` using Go's `testing` package.

To execute the suite with `go test`:

```bash
# Note: Go requires test files to end in *_test.go for `go test` discovery
go test -v ./...
```

## Project Status

Completed.

## What I Learned

- Reading and writing files using Go's `os` package (`os.ReadFile`, `os.WriteFile`).
- Designing a multi-pass text processing pipeline: tokenization, modifier parsing, contextual replacement, and punctuation-aware reconstruction.
- Handling edge cases in string manipulation, numeric base parsing with `strconv.ParseInt`, and writing unit tests with Go's `testing` package.

## Author

Adanu Oche Gabriel

GitHub: https://github.com/Aocheg
