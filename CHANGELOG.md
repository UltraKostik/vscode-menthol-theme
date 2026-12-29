## [0.0.5] - 2026-12-29

### Added
- WCAG AA compliance improvements across all three themes
- New language-specific rules: Go builtin functions, Rust attributes, TOML array keys, C++ `delete` operator
- TODO/FIXME comment highlighting (bold accent)
- New semantic tokens: `*.async`, `*.defaultLibrary`

### Changed
- Raised `editorLineNumber.foreground` for better contrast (Standard: `#4A7A7A`, Dark: `#3A6A6A`, HC: `#A0A0A0`)
- Slightly brightened `keyword` color in Standard/Dark themes to pass WCAG AA
- Added explicit `errorForeground` to all three themes
- Adjusted `editorWhitespace.foreground` for better visibility
- Removed duplicate `tokenColors` rules (Markdown Bold/Italic/Link/Headings/Fenced Code Block/List) across all themes

### Fixed
- Duplicate token color definitions that could cause inconsistent highlighting
- Contrast issues on line numbers and keywords in Standard and Dark themes

## [0.0.4] - 2026-10-28

### Added
- Menthol Theme High Contrast: high-accessibility variation with pure black background and bright accent colors for maximum readability
- Extended Markdown support: distinct colors for headings, bold/italic text, blockquotes, inline code, lists, and links
- Extended YAML and TOML support: distinct colors for keys, strings, comments, arrays, and punctuation
- New editor UI colors: indent guides, whitespace rendering, inline debug values, and GitHub Copilot Chat interface elements
- Semantic highlighting for Dart (variables, annotations, properties) and TOML array keys

### Changed
- Updated README documentation: restructured for a more formal presentation and added installation instructions for Open VSX
- Removed emojis from documentation for a cleaner appearance
- Replaced duplicate language-specific rules with generic scopes for better performance and consistency
- Improved contrast for invalid/illegal syntax (added underline)

### Fixed
- Removed italic font style from boolean values (True/False) for better readability
- Removed italic font style from CSS property names (margin, padding, etc.)

## [0.0.3] - 2026-07-24

### Added
- Menthol Theme Dark: deeper, more contrast version
- Optimized images for faster loading
- New semantic colors: import/export, references, pointers, unsafe, abstract, static, deprecated
- Support for GraphQL, Prisma, GitGutter
- New UI colors: panel headers, status bar errors, inlay hints active state

### Changed
- Lighter color for async functions
- Refined Markdown bold/italic
- Better Git conflict visibility

### Fixed
- Removed f-string font styles
- Fixed Exceptions scope and code lens contrast
- Corrected semantic token structure

## [0.0.2] - 2026-07-21

### Changed
- Improved README.md documentation with detailed installation instructions, color palette overview, and contribution guidelines

## [0.0.1] - 2026-07-21

### Added
- Initial release of Menthol Theme
- Modern dark theme with mint accents
- Semantic highlighting for better code readability
- Full UI customization: editor, sidebar, terminal, minimap, notifications
- Git decorations and diff highlighting
- Extensive language support with successful testing on: Python, JavaScript, TypeScript, Java, C++, C#, Go, Rust, PHP, SQL, HTML, CSS, Markdown, JSON, YAML, TOML, Shell and Dockerfile
