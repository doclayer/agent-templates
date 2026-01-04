# Code Docstring Generator Examples

This directory contains examples for the Code Docstring Generator agent template. The agent analyzes Python code and generates comprehensive documentation following standard docstring conventions.

## Expected Output Fields

### Core Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Function, method, or class name |
| `document_type` | enum | Yes | python_function, python_method, python_class, python_module, python_decorator |
| `purpose` | string | Yes | One-line summary of functionality |
| `description` | string | No | Extended explanation for complex constructs |

### Parameter Documentation

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `parameters` | array[object] | No | Function/method parameters |
| `parameters[].name` | string | Yes | Parameter name |
| `parameters[].type` | string | Yes | Type hint (Python 3.10+ style) |
| `parameters[].default` | string | No | Default value if any |
| `parameters[].description` | string | No | Parameter description |
| `parameters[].required` | boolean | No | Whether parameter is required |

### Return and Exception Documentation

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `return_type` | string | No | Return type annotation |
| `return_description` | string | No | Description of return value |
| `raises` | array[object] | No | Exceptions that may be raised |
| `raises[].exception` | string | Yes | Exception class name |
| `raises[].condition` | string | No | When the exception is raised |

### Additional Metadata

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `decorators` | array[string] | No | Decorators applied |
| `is_async` | boolean | No | Whether async function |
| `is_generator` | boolean | No | Whether yields values |
| `complexity.time` | string | No | Time complexity (Big-O) |
| `complexity.space` | string | No | Space complexity (Big-O) |
| `side_effects` | array[string] | No | State mutations or I/O |
| `examples` | array[object] | No | Usage examples |
| `docstring_style` | enum | No | google, numpy, sphinx, epytext, none |

### Class-Specific Fields

| Field | Type | Description |
|-------|------|-------------|
| `class_attributes` | array[object] | Class-level attributes |
| `methods` | array[string] | Method names |
| `parent_class` | string | Parent class if inheriting |

## Docstring Styles Supported

| Style | Example |
|-------|---------|
| Google | `Args:`, `Returns:`, `Raises:` sections |
| NumPy | `Parameters`, `Returns`, `Raises` with underlines |
| Sphinx | `:param name:`, `:type name:`, `:returns:` |
| Epytext | `@param name:`, `@type name:`, `@return:` |

## Example Coverage

1. **001/**: Standard function with type hints, parameters, and return value
2. **002/**: Async class with decorators, exception handling, and complexity analysis

## Formatting Guidelines

- **Type hints**: Use Python 3.10+ union syntax (`str | None` not `Optional[str]`)
- **Complexity**: Include Big-O analysis for non-trivial algorithms
- **Side effects**: Document any state mutations, file I/O, or network calls
- **Examples**: Include doctest-compatible examples where appropriate

## Common Pitfalls

- Infer types from default values when type hints are missing
- Distinguish between instance methods, class methods, and static methods
- Document generator functions with `Yields` instead of `Returns`
- Note async context requirements for coroutines
- Extract exception types from explicit raise statements
