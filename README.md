# Go ASCII Art Generator

A command-line application written in **Go** that converts ordinary text into ASCII banner art using different banner styles.

The project supports three banner formats: **Standard**, **Shadow**, and **Thinkertoy**.

## Features

- Generate ASCII banner art from text input.
- Support for Standard, Shadow, and Thinkertoy banner styles.
- Load character representations from banner files.
- Render text using the selected banner format.
- Handle multiline input.
- Process command-line arguments.
- Validate user input.
- Include unit tests using Go's built-in testing package.

## Built With

- **Go**
- Go standard library
- File handling
- Slices and loops
- String processing
- Go `testing` package

## Getting Started

### Prerequisites

- Go installed on your machine.

Check your installation:

```bash
go version
```

### Installation

Clone the repository:

```bash
git clone <YOUR-ASCII-ART-REPOSITORY-URL>
```

Move into the repository directory:

```bash
cd <REPOSITORY-DIRECTORY>
```

## Running the Application

The application is designed to run from the command line.

```bash
go run .
```

Check the application's argument handling and usage instructions in the source code before supplying text or banner options. The exact command syntax should be documented here once confirmed against the current implementation.

## Banner Styles

| Style | Description |
|---|---|
| Standard | A conventional ASCII banner style |
| Shadow | A banner style with a shadow-like appearance |
| Thinkertoy | An alternative stylized banner format |

The banner files provide the character patterns used by the renderer.

## Testing

Run the Go test suite from the project root:

```bash
go test ./...
```

## What This Project Demonstrates

- Reading banner data from files.
- Working with strings, slices, loops, and indexes.
- Rendering output from stored character patterns.
- Handling multiline text.
- Processing command-line arguments.
- Validating input.
- Writing unit tests with Go's standard testing tools.

## Project Notes

The application relies on its banner files to render the supported styles. Keep the banner data available in the expected project location when running the program.

## Future Improvements

- Add examples of generated output for each banner style.
- Document the exact command-line interface and supported arguments.
- Improve error messages for missing or invalid banner files.
- Expand test coverage for multiline input and edge cases.
- Add automated checks through GitHub Actions.

## Author

**Godwin Emaikwu**

- GitHub: [@KvngRagnar](https://github.com/KvngRagnar)
- LinkedIn: [Godwin Emaikwu](https://linkedin.com/in/godwin-emaikwu-61a58a245)

---

A practical Go project focused on file processing, text rendering, command-line development, and testing.
