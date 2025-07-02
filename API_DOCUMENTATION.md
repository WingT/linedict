# Linedict API Documentation

## Overview

Linedict is an efficient dictionary application for X Window System that provides real-time translations using the Youdao web dictionary service. The project consists of several key components:

- **Main Application**: Interactive dictionary interface with X11 window management
- **Drawing Library (drw)**: Custom graphics rendering for X11
- **Lookup Library**: Web-based dictionary lookup using libcurl and PCRE
- **Utility Functions**: Common helper functions for memory management and error handling

## Table of Contents

1. [Installation & Dependencies](#installation--dependencies)
2. [Main Application API](#main-application-api)
3. [Drawing Library API](#drawing-library-api)
4. [Lookup Library API](#lookup-library-api)
5. [Utility Functions API](#utility-functions-api)
6. [Configuration API](#configuration-api)
7. [Usage Examples](#usage-examples)
8. [Build Instructions](#build-instructions)

## Installation & Dependencies

### Required Dependencies
- **X11 libraries**: Xlib, Xft, Xinerama
- **libcurl**: For HTTP requests to Youdao dictionary
- **libpcre**: For regular expression parsing of HTML responses
- **fontconfig**: For font management

### Installation
```bash
# Install dependencies (Ubuntu/Debian)
sudo apt-get install libx11-dev libxft-dev libxinerama-dev libcurl4-openssl-dev libpcre3-dev libfontconfig1-dev

# Build and install
make clean install
```

---

## Main Application API

### Application Entry Point

#### `int main(int argc, char *argv[])`
**Description**: Main application entry point that initializes the X11 environment, creates the user interface, and runs the event loop.

**Parameters**:
- `argc`: Argument count
- `argv`: Command line arguments

**Command Line Options**:
- `-v`: Print version information
- `-fn <font>`: Specify font (e.g., "monospace:size=12")
- `-m <monitor>`: Specify monitor number for multi-monitor setups
- `-bg <color>`: Set background color (e.g., "#222222")
- `-fg <color>`: Set foreground color (e.g., "#bbbbbb")

**Returns**: Exit code (typically 1 for normal termination)

**Example**:
```bash
# Run with custom font and colors
./linedict -fn "DejaVu Sans Mono:size=14" -bg "#1a1a1a" -fg "#ffffff"
```

### Core Application Functions

#### `static void setup(void)`
**Description**: Initializes the application window, input methods, and drawing context.

**Features**:
- Creates main window with proper positioning
- Initializes X Input Method (XIM) for international text support
- Sets up Xinerama multi-monitor support
- Configures window attributes and event masks

#### `static void run(void)`
**Description**: Main event loop that processes X11 events and user interactions.

**Handled Events**:
- `KeyPress`: Text input and keyboard shortcuts
- `Expose`: Window redraw events
- `FocusIn`: Window focus management
- `VisibilityNotify`: Window visibility changes
- `SelectionNotify`: Clipboard paste operations

#### `static void cleanup(void)`
**Description**: Properly releases all allocated resources and closes X11 connections.

**Cleanup Operations**:
- Releases keyboard grab
- Frees color schemes and drawing context
- Synchronizes and closes X11 display

### Input Handling

#### `static void keypress(XKeyEvent *ev)`
**Description**: Processes keyboard input events and executes corresponding actions.

**Supported Key Combinations**:

| Key Combination | Action |
|-----------------|--------|
| `Ctrl+C` or `Escape` | Exit application |
| `Enter` | Perform dictionary lookup |
| `Ctrl+A` | Move cursor to beginning |
| `Ctrl+E` | Move cursor to end |
| `Ctrl+U` | Delete all text left of cursor |
| `Ctrl+K` | Delete all text right of cursor |
| `Ctrl+W` | Delete previous word |
| `Ctrl+Y` | Paste from clipboard |
| `Backspace` | Delete character before cursor |
| `Delete` | Delete character after cursor |
| `Left/Right` | Move cursor |

#### `static void insert(const char *str, ssize_t n)`
**Description**: Inserts text at the current cursor position.

**Parameters**:
- `str`: Text to insert
- `n`: Number of characters to insert (negative values for deletion)

### Display Functions

#### `static void draw_input(void)`
**Description**: Renders the input field with current text and cursor position.

**Features**:
- Displays current input text
- Shows cursor position as a vertical line
- Applies current color scheme

#### `static void draw_output(char *txt)`
**Description**: Renders dictionary lookup results in a separate window.

**Parameters**:
- `txt`: Formatted result text with newline separators

**Features**:
- Creates result window below input field
- Supports multi-line output
- Automatically sizes window based on content
- Handles NULL/empty results by hiding result window

---

## Drawing Library API

The drawing library provides a high-level abstraction over X11 graphics operations.

### Core Structures

#### `typedef struct Drw`
**Description**: Main drawing context containing X11 display information and rendering state.

**Members**:
```c
typedef struct {
    unsigned int w, h;    // Dimensions
    Display *dpy;         // X11 display
    int screen;           // Screen number
    Window root;          // Root window
    Drawable drawable;    // Drawing surface
    GC gc;               // Graphics context
    Clr *scheme;         // Color scheme
    Fnt *fonts;          // Font list
} Drw;
```

#### `typedef struct Fnt`
**Description**: Font structure supporting font fallback chains.

**Members**:
```c
typedef struct Fnt {
    Display *dpy;        // X11 display
    unsigned int h;      // Font height
    XftFont *xfont;      // Xft font object
    FcPattern *pattern;  // Fontconfig pattern
    struct Fnt *next;    // Next font in chain
} Fnt;
```

#### `typedef XftColor Clr`
**Description**: Color type alias for Xft colors.

#### `typedef struct Cur`
**Description**: Cursor structure for custom mouse cursors.

### Drawing Context Management

#### `Drw *drw_create(Display *dpy, int screen, Window win, unsigned int w, unsigned int h)`
**Description**: Creates a new drawing context.

**Parameters**:
- `dpy`: X11 display connection
- `screen`: Screen number
- `win`: Root window
- `w`, `h`: Initial dimensions

**Returns**: Pointer to new Drw structure or NULL on failure

**Example**:
```c
Display *dpy = XOpenDisplay(NULL);
Window root = RootWindow(dpy, DefaultScreen(dpy));
Drw *drw = drw_create(dpy, DefaultScreen(dpy), root, 800, 600);
```

#### `void drw_resize(Drw *drw, unsigned int w, unsigned int h)`
**Description**: Resizes the drawing surface.

**Parameters**:
- `drw`: Drawing context
- `w`, `h`: New dimensions

#### `void drw_free(Drw *drw)`
**Description**: Releases drawing context and associated resources.

**Parameters**:
- `drw`: Drawing context to free

### Font Management

#### `Fnt *drw_fontset_create(Drw *drw, const char *fonts[], size_t fontcount)`
**Description**: Creates a font set with fallback support.

**Parameters**:
- `drw`: Drawing context
- `fonts`: Array of font names
- `fontcount`: Number of fonts in array

**Returns**: Pointer to font chain or NULL on failure

**Example**:
```c
const char *fonts[] = {
    "DejaVu Sans Mono:size=12",
    "Noto Sans CJK:size=12",
    "monospace:size=12"
};
Fnt *fontset = drw_fontset_create(drw, fonts, 3);
```

#### `void drw_fontset_free(Fnt *font)`
**Description**: Recursively frees a font chain.

**Parameters**:
- `font`: First font in chain

#### `unsigned int drw_fontset_getwidth(Drw *drw, const char *text)`
**Description**: Calculates text width using current font set.

**Parameters**:
- `drw`: Drawing context
- `text`: Text to measure

**Returns**: Width in pixels

#### `void drw_font_getexts(Fnt *font, const char *text, unsigned int len, unsigned int *w, unsigned int *h)`
**Description**: Gets text extents for a specific font.

**Parameters**:
- `font`: Font to use
- `text`: Text to measure
- `len`: Text length
- `w`, `h`: Output width and height pointers

### Color Management

#### `void drw_clr_create(Drw *drw, Clr *dest, const char *clrname)`
**Description**: Creates a color from color name or hex value.

**Parameters**:
- `drw`: Drawing context
- `dest`: Destination color structure
- `clrname`: Color name (e.g., "red", "#ff0000")

**Example**:
```c
Clr background;
drw_clr_create(drw, &background, "#222222");
```

#### `Clr *drw_scm_create(Drw *drw, const char *clrnames[], size_t clrcount)`
**Description**: Creates a color scheme array.

**Parameters**:
- `drw`: Drawing context
- `clrnames`: Array of color names
- `clrcount`: Number of colors

**Returns**: Pointer to color array or NULL on failure

**Example**:
```c
const char *colors[] = {"#bbbbbb", "#222222"};
Clr *scheme = drw_scm_create(drw, colors, 2);
```

### Drawing Operations

#### `void drw_setfontset(Drw *drw, Fnt *set)`
**Description**: Sets the active font set for drawing operations.

#### `void drw_setscheme(Drw *drw, Clr *scm)`
**Description**: Sets the active color scheme.

#### `void drw_rect(Drw *drw, int x, int y, unsigned int w, unsigned int h, int filled, int invert)`
**Description**: Draws a rectangle.

**Parameters**:
- `drw`: Drawing context
- `x`, `y`: Position
- `w`, `h`: Dimensions
- `filled`: 1 for filled rectangle, 0 for outline
- `invert`: 1 to invert colors

**Example**:
```c
// Draw filled background rectangle
drw_rect(drw, 0, 0, 800, 30, 1, 0);
```

#### `int drw_text(Drw *drw, int x, int y, unsigned int w, unsigned int h, unsigned int lpad, const char *text, int invert)`
**Description**: Renders text with automatic font fallback and Unicode support.

**Parameters**:
- `drw`: Drawing context
- `x`, `y`: Position
- `w`, `h`: Bounding box (0 for automatic)
- `lpad`: Left padding
- `text`: Text to render
- `invert`: 1 to invert colors

**Returns**: Final X position after text

**Features**:
- Automatic font fallback for unsupported characters
- Unicode (UTF-8) support
- Text truncation with ellipsis if too long
- Font caching for performance

#### `void drw_map(Drw *drw, Window win, int x, int y, unsigned int w, unsigned int h)`
**Description**: Copies drawing surface to window (displays the rendered content).

**Parameters**:
- `drw`: Drawing context
- `win`: Target window
- `x`, `y`: Source position
- `w`, `h`: Dimensions to copy

### Cursor Management

#### `Cur *drw_cur_create(Drw *drw, int shape)`
**Description**: Creates a custom cursor.

**Parameters**:
- `drw`: Drawing context
- `shape`: X11 cursor shape constant

**Returns**: Pointer to cursor structure

#### `void drw_cur_free(Drw *drw, Cur *cursor)`
**Description**: Frees cursor resources.

---

## Lookup Library API

The lookup library handles web-based dictionary queries using libcurl and PCRE.

### Main Lookup Function

#### `char *lookup(char *txt)`
**Description**: Performs dictionary lookup using Youdao web service.

**Parameters**:
- `txt`: Word or phrase to look up

**Returns**: Formatted result string or NULL on failure/cancellation

**Features**:
- Automatic URL encoding of search terms
- Asynchronous HTTP requests with cancellation support
- HTML parsing using regular expressions
- Multiple result types (pronunciation, meanings, translations)

**Example**:
```c
char *result = lookup("hello");
if (result && result[0]) {
    printf("Definition: %s\n", result);
}
```

### Internal Processing Functions

#### `void strip(char *txt)`
**Description**: Removes leading and trailing whitespace from input text.

**Parameters**:
- `txt`: Input text to process

**Side Effects**: Stores cleaned text in global `word_buf`

#### `void urlencode(char *s)`
**Description**: URL-encodes text for web requests.

**Parameters**:
- `s`: String to encode

**Side Effects**: Stores encoded URL in global `url` variable

#### `void yd_find_pronounce(void)`
**Description**: Extracts pronunciation information from HTML response using PCRE.

**Regex Pattern**: `<span class=\"pronounce\">(\\S*)\\s*<span.*?>(\\S+)<`

#### `void yd_find_meaning(void)`
**Description**: Extracts word meanings from HTML response.

**Process**:
1. Finds translation container: `<div class=\"trans-container\">.*?</div>`
2. Extracts individual meanings: `<li>(.*?)</li>`
3. Stores up to `MAXMEANING` (20) definitions

#### `void yd_find_translation(void)`
**Description**: Extracts translations for phrases or sentences.

**Regex Pattern**: `<div id=\"fanyiToggle\">.*?<p>.*?</p>.*?<p>(.*?)</p>`

#### `void yd_construct_result(void)`
**Description**: Combines pronunciation, meanings, and translations into final output.

**Output Format**:
```
[pronunciation]
meaning 1
meaning 2
...
[translation if no meanings found]
```

### HTTP Request Management

#### `size_t write_callback(char *ptr, size_t size, size_t nmemb, void *userdata)`
**Description**: Callback function for libcurl to handle incoming data.

**Parameters**:
- `ptr`: Data buffer
- `size`: Size of each element
- `nmemb`: Number of elements
- `userdata`: User-defined data (unused)

**Returns**: Number of bytes processed

#### `int check_event(void)`
**Description**: Checks for X11 events during HTTP requests to allow cancellation.

**Returns**: 1 if cancellation requested (Ctrl+C), 0 otherwise

**Features**:
- Non-blocking event checking
- Supports Ctrl+C cancellation during requests
- Maintains UI responsiveness during network operations

### Global Variables

```c
char yd_content[1024*1024*8];      // HTTP response buffer (8MB)
char yd_pronounce[BUFSIZ];         // Pronunciation text
char yd_meaning[MAXMEANING][BUFSIZ]; // Array of meanings
char yd_translation[BUFSIZ];       // Translation text
char yd_output_text[BUFSIZ];       // Final formatted output
char word_buf[BUFSIZ];             // Cleaned input word
char url[BUFSIZ];                  // Constructed request URL
```

---

## Utility Functions API

### Memory Management

#### `void *ecalloc(size_t nmemb, size_t size)`
**Description**: Safe memory allocation with error checking.

**Parameters**:
- `nmemb`: Number of elements
- `size`: Size of each element

**Returns**: Pointer to allocated memory

**Features**:
- Automatically calls `die()` on allocation failure
- Zero-initializes allocated memory
- Equivalent to `calloc()` with error handling

**Example**:
```c
char *buffer = ecalloc(100, sizeof(char));
// No need to check for NULL - function handles errors
```

### Error Handling

#### `void die(const char *fmt, ...)`
**Description**: Prints error message and terminates program.

**Parameters**:
- `fmt`: Printf-style format string
- `...`: Format arguments

**Features**:
- Variable argument support
- Automatic error code handling (errno)
- Immediate program termination

**Example**:
```c
die("Failed to open file: %s", filename);
die("Network error:");  // Will append errno description
```

### Utility Macros

#### `#define MAX(A, B) ((A) > (B) ? (A) : (B))`
**Description**: Returns the maximum of two values.

#### `#define MIN(A, B) ((A) < (B) ? (A) : (B))`
**Description**: Returns the minimum of two values.

#### `#define BETWEEN(X, A, B) ((A) <= (X) && (X) <= (B))`
**Description**: Checks if X is between A and B (inclusive).

**Example**:
```c
if (BETWEEN(mouse_x, window_x, window_x + window_width)) {
    // Mouse is within window bounds
}
```

---

## Configuration API

Configuration is handled through compile-time definitions in `config.def.h`.

### Font Configuration

#### `static const char *fonts[]`
**Description**: Array of font specifications with fallback support.

**Default**: `{"monospace:size=12"}`

**Format**: Fontconfig pattern strings

**Example**:
```c
static const char *fonts[] = {
    "DejaVu Sans Mono:size=14:style=Bold",
    "Noto Sans CJK JP:size=14",
    "monospace:size=14"
};
```

### Color Scheme

#### `static const char *colors[2]`
**Description**: Foreground and background colors.

**Indices**:
- `colors[0]`: Foreground color (text)
- `colors[1]`: Background color (window)

**Default**: `{"#bbbbbb", "#222222"}`

**Example**:
```c
static const char *colors[2] = {
    "#ffffff",  // White text
    "#000000"   // Black background
};
```

### Input Handling

#### `static const char worddelimiters[]`
**Description**: Characters considered word boundaries for Ctrl+W deletion.

**Default**: `" "` (space only)

**Example**:
```c
static const char worddelimiters[] = " /?\"&[](){}";
```

---

## Usage Examples

### Basic Dictionary Lookup

```bash
# Start linedict
./linedict

# Type a word and press Enter
# Example: type "hello" and press Enter
# Result window will show pronunciation and meanings
```

### Custom Appearance

```bash
# Dark theme with larger font
./linedict -fn "DejaVu Sans Mono:size=16" -bg "#1a1a1a" -fg "#e0e0e0"

# Light theme
./linedict -bg "#ffffff" -fg "#000000"
```

### Multi-Monitor Setup

```bash
# Use specific monitor (0-indexed)
./linedict -m 1
```

### Keyboard Shortcuts Usage

```text
Input Field Shortcuts:
- Ctrl+A: Jump to beginning of line
- Ctrl+E: Jump to end of line  
- Ctrl+U: Clear all text before cursor
- Ctrl+K: Clear all text after cursor
- Ctrl+W: Delete previous word
- Ctrl+Y: Paste from X11 clipboard
- Enter: Perform lookup
- Escape or Ctrl+C: Exit application

Navigation:
- Left/Right arrows: Move cursor
- Backspace/Delete: Character deletion
```

### Programming Integration

```c
#include "drw.h"
#include "util.h"

// External lookup function
extern char *lookup(char *word);

int main() {
    // Initialize display
    Display *dpy = XOpenDisplay(NULL);
    if (!dpy) die("Cannot open display");
    
    // Create drawing context
    Drw *drw = drw_create(dpy, DefaultScreen(dpy), 
                         RootWindow(dpy, DefaultScreen(dpy)), 
                         800, 600);
    
    // Create font set
    const char *fonts[] = {"monospace:size=12"};
    Fnt *fontset = drw_fontset_create(drw, fonts, 1);
    
    // Create color scheme
    const char *colors[] = {"#ffffff", "#000000"};
    Clr *scheme = drw_scm_create(drw, colors, 2);
    
    // Set up drawing
    drw_setfontset(drw, fontset);
    drw_setscheme(drw, scheme);
    
    // Perform lookup
    char *result = lookup("example");
    
    // Render result
    if (result) {
        drw_text(drw, 10, 10, 0, 0, 5, result, 0);
    }
    
    // Cleanup
    drw_fontset_free(fontset);
    free(scheme);
    drw_free(drw);
    XCloseDisplay(dpy);
    
    return 0;
}
```

---

## Build Instructions

### Makefile Targets

```bash
# Clean build artifacts
make clean

# Compile only
make

# Compile and install
make install

# Install to custom prefix
make PREFIX=/opt/linedict install

# Debug build
make DEBUG=1
```

### Custom Configuration

```bash
# Copy default config and modify
cp config.def.h config.h
# Edit config.h with your preferences
make clean install
```

### Dependencies Installation

#### Ubuntu/Debian
```bash
sudo apt-get install build-essential libx11-dev libxft-dev \
    libxinerama-dev libcurl4-openssl-dev libpcre3-dev \
    libfontconfig1-dev pkg-config
```

#### Fedora/RHEL
```bash
sudo dnf install gcc make libX11-devel libXft-devel \
    libXinerama-devel libcurl-devel pcre-devel \
    fontconfig-devel pkgconfig
```

#### Arch Linux
```bash
sudo pacman -S base-devel libx11 libxft libxinerama \
    curl pcre fontconfig
```

### Troubleshooting

**Font Issues**:
```bash
# List available fonts
fc-list | grep -i mono

# Test font availability
fc-match "DejaVu Sans Mono:size=12"
```

**Network Issues**:
- Ensure curl can access youdao.com
- Check firewall settings
- Verify DNS resolution

**X11 Issues**:
- Ensure DISPLAY variable is set
- Check X11 forwarding for SSH sessions
- Verify X11 development libraries are installed

---

## API Constants and Enums

### Color Scheme Indices
```c
enum { ColFg, ColBg };  // Foreground and background color indices
```

### Maximum Values
```c
#define MAXMEANING 20   // Maximum number of word meanings
#define BUFSIZ 1024     // Standard buffer size
```

### UTF-8 Support
```c
#define UTF_INVALID 0xFFFD  // Invalid UTF-8 character replacement
#define UTF_SIZ 4           // Maximum UTF-8 character size
```

This documentation covers all public APIs, functions, and components of the linedict project. Each section includes detailed parameter descriptions, return values, usage examples, and practical implementation guidance.