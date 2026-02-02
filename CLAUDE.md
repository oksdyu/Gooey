# CLAUDE.md - AI Assistant Guide for Gooey

## Project Overview

**Gooey** is a Python library that converts command-line Python applications into cross-platform GUI applications with minimal code changes. By simply adding a `@Gooey` decorator to a function containing `argparse` declarations, the library generates a wxPython-based graphical interface.

**Version:** 1.2.0-ALPHA
**License:** MIT
**Python Support:** 3.6+
**Primary Dependency:** wxPython 4.1.0+

### Core Concept

```python
from gooey import Gooey

@Gooey
def main():
    parser = ArgumentParser()
    parser.add_argument('--filename', help='File to process')
    args = parser.parse_args()
    # rest of code
```

## Codebase Structure

```
gooey/
├── __init__.py              # Public API exports (Gooey, GooeyParser, Events, etc.)
├── __main__.py              # Entry point for running as module
├── gui/                     # GUI components and application logic
│   ├── application/         # Main application container (RGooey component)
│   │   ├── application.py   # Core application logic using rewx
│   │   └── components.py    # Reusable UI building blocks
│   ├── components/          # UI component implementations
│   │   ├── config.py        # Configuration page layouts
│   │   ├── console.py       # Output console display
│   │   ├── header.py        # Application header
│   │   ├── footer.py        # Application footer with buttons
│   │   ├── sidebar.py       # Navigation sidebar
│   │   ├── tabbar.py        # Tabbed navigation
│   │   ├── menubar.py       # Menu bar implementation
│   │   ├── modals.py        # Dialog/modal implementations
│   │   ├── layouts/         # Layout management
│   │   ├── filtering/       # Input filtering (prefix_filter)
│   │   ├── options/         # Widget options and validators
│   │   ├── widgets/         # Individual form widgets
│   │   │   ├── bases.py     # Base widget classes (BaseWidget, TextContainer)
│   │   │   ├── textfield.py # Text input widget
│   │   │   ├── checkbox.py  # Checkbox widget
│   │   │   ├── dropdown.py  # Dropdown selector
│   │   │   ├── choosers.py  # File/Dir/Color choosers
│   │   │   ├── slider.py    # Slider widget
│   │   │   ├── listbox.py   # Multi-select listbox
│   │   │   ├── textarea.py  # Multi-line text area
│   │   │   └── ...          # Other widget implementations
│   │   └── util/            # UI utilities
│   ├── lang/                # Internationalization (i18n)
│   ├── util/                # GUI utilities (wx_util, time, quoting, etc.)
│   ├── state.py             # Application state management
│   ├── events.py            # Event definitions
│   ├── processor.py         # Process execution controller
│   ├── pubsub.py            # Publish/subscribe messaging
│   └── constants.py         # UI constants and font weights
├── python_bindings/         # Core Python integration layer
│   ├── gooey_decorator.py   # @Gooey decorator implementation
│   ├── gooey_parser.py      # GooeyParser class
│   ├── argparse_to_json.py  # Argparse -> JSON conversion
│   ├── types.py             # Type definitions (TypedDict classes)
│   ├── constants.py         # Events namedtuple (VALIDATE_FORM, ON_SUCCESS, ON_ERROR)
│   ├── parameters.py        # Parameter handling
│   ├── control.py           # Handler selection logic
│   ├── dynamics.py          # Dynamic UI updates
│   └── schema.py            # Configuration schema
├── images/                  # Default icons (PNG format)
│   ├── config_icon.png
│   ├── error_icon.png
│   ├── success_icon.png
│   ├── running_icon.png
│   └── program_icon.png/ico/icns
├── languages/               # Translation files (JSON)
│   ├── english.json
│   ├── french.json
│   ├── german.json
│   └── ... (18+ languages)
├── tests/                   # Test suite
│   ├── test_*.py            # Unit tests
│   ├── integration/         # Integration tests
│   ├── dynamics/            # Dynamic update tests
│   └── processor/           # Process controller tests
└── util/                    # General utilities
```

## Architecture

### Component Model

Gooey uses **rewx** (React-like wx) for declarative UI composition. The main application component is `RGooey` in `gui/application/application.py`.

**Key Classes:**
- `RGooey` - Main application container (rewx Component)
- `ProcessController` - Manages subprocess execution
- `ConfigPage` / `TabbedConfigPage` - Form configuration pages
- `Console` - Output display component
- `BaseWidget` / `TextContainer` - Widget base classes

### Data Flow

1. **Initialization:**
   - `@Gooey` decorator wraps user's main function
   - Decorator monkey-patches `ArgumentParser.parse_args`
   - When invoked, argparse definitions are captured and converted to JSON

2. **GUI Generation:**
   - `argparse_to_json.py` converts argparse actions to widget specifications
   - Widget types are auto-selected based on argparse action types
   - `GooeyParser` allows explicit widget specification via `widget=` parameter

3. **Execution:**
   - User fills form and clicks Start
   - Form values are formatted back to CLI arguments
   - User's program is re-invoked as subprocess with arguments
   - stdout/stderr is captured and displayed in Console

### Widget Type Mapping

| Argparse Action | Default Widget |
|-----------------|----------------|
| `store` | TextField |
| `store_const`, `store_true`, `store_false` | CheckBox |
| `count` | Dropdown |
| `version` | CheckBox |
| `append` | TextField |
| Mutually exclusive group | RadioGroup |
| `choices` | Dropdown |
| `FileType('r')` | FileChooser |
| `FileType('w')` | FileSaver |

**Custom Widgets (via GooeyParser):**
- FileChooser, DirChooser, MultiFileChooser, FileSaver
- DateChooser, TimeChooser, ColourChooser
- Slider, IntegerField, DecimalField
- FilterableDropdown, Listbox, PasswordField
- BlockCheckbox, Textarea

## Development Guidelines

### Code Style

**Two style conventions exist:**

1. **`python_bindings/` package** - Follows PEP8 (public API)
   - snake_case for functions and variables
   - This is the user-facing API

2. **Everything else (especially `gui/`)** - Follows wxPython's camelCase
   - camelCase for methods matching wx conventions
   - This is internal implementation

### Branch Strategy

- **`master`** - Latest stable release (mirrors PyPI)
- **Release branches** - Format: `{semver}-release` (e.g., `1.2.1-release`)
- **Development** - All PRs should target the current release branch, NOT master

### Testing

Tests use Python's `unittest` framework:

```bash
# Run all tests
python -m pytest gooey/tests/

# Run specific test file
python -m pytest gooey/tests/test_argparse_to_json.py

# Run specific test
python -m pytest gooey/tests/test_argparse_to_json.py::TestArgparse::test_mutex_groups_conversion
```

**Test Categories:**
- `test_*.py` - Unit tests for individual components
- `integration/` - End-to-end integration tests
- `dynamics/` - Dynamic UI update tests
- `processor/` - Subprocess execution tests

### Key Files to Understand

| File | Purpose |
|------|---------|
| `python_bindings/gooey_decorator.py` | Entry point - the `@Gooey` decorator |
| `python_bindings/argparse_to_json.py` | Converts argparse to widget specs |
| `python_bindings/types.py` | All TypedDict type definitions |
| `gui/application/application.py` | Main GUI application logic |
| `gui/components/widgets/bases.py` | Widget base classes |
| `gui/state.py` | Application state management |
| `gui/processor.py` | Subprocess execution |

## Common Modifications

### Adding a New Widget

1. Create widget class in `gui/components/widgets/` extending `TextContainer`
2. Implement required methods: `getWidget()`, `setValue()`, `getValue()`, `formatOutput()`
3. Register widget type in `argparse_to_json.py` mapping
4. Add type definition in `python_bindings/types.py`
5. Write tests in `tests/`

### Adding a New Language

1. Create `{language}.json` in `gooey/languages/`
2. Copy structure from `english.json`
3. Translate all key-value pairs
4. Use via `@Gooey(language='language')`

### Modifying Gooey Parameters

1. Add parameter to `GooeyParams` TypedDict in `python_bindings/types.py`
2. Add default value in `python_bindings/parameters.py`
3. Handle parameter in relevant GUI components
4. Update README.md documentation

## Dependencies

**Core:**
- `wxpython>=4.1.0` - GUI framework
- `re-wx>=0.0.9` - React-like wx bindings
- `Pillow>=4.3.0` - Image processing
- `psutil>=5.4.2` - Process utilities

**Utilities:**
- `colored>=1.3.93` - Terminal colors
- `pygtrie>=2.3.3` - Trie data structure
- `typing-extensions==3.10.0.2` - Extended typing support

## Important Considerations

### Backward Compatibility
- Always maintain backward compatibility
- Deprecated features should work but may show warnings
- Test on Python 3.6+ (3.7+ preferred, 3.6 uses dataclasses backport)

### Cross-Platform
- GUI must work on Windows, macOS, and Linux
- Test icon formats: PNG (all), ICO (Windows), ICNS (macOS)
- Path handling must work across platforms

### State Management
State is tracked in two places (legacy design being refactored):
1. `RGooey.state` - React-style state on the component
2. WX Form Elements themselves - Widget internal state

Use `fullState()` method to get merged canonical state.

### Events System
Lifecycle events are opt-in via `use_events`:
```python
@Gooey(use_events=[Events.VALIDATE_FORM, Events.ON_SUCCESS, Events.ON_ERROR])
```

### Signal Handling
The `shutdown_signal` parameter controls how Stop button terminates processes:
- Default varies by platform
- See `docs/Gracefully-Stopping.md` for details

## Debugging Tips

1. **Enable build config dump:** `@Gooey(dump_build_config=True)` saves JSON config
2. **Disable preview warning:** `@Gooey(show_preview_warning=False)` for alpha versions
3. **Console output:** Check `ProcessController` for subprocess issues
4. **Widget issues:** Start from `bases.py` and trace through widget hierarchy

## External Resources

- [Examples Repository](https://github.com/chriskiehl/GooeyExamples)
- [Packaging Guide](docs/packaging/Packaging-Gooey.md)
- [Release Notes](docs/releases/)
- [Gooey Options Documentation](docs/Gooey-Options.md)
