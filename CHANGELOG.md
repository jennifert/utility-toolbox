# Changelog

All notable changes to this project will be documented in this file.

This project uses a simple changelog format with the following sections when needed:

- Added
- Changed
- Fixed
- Removed

## [Unreleased]

### Added

#### Site

- Initial Next.js project setup
- Base site shell with shared layout, header, and footer
- Home page
- About page
- Privacy Policy page
- Basic documentation files
- MIT license
- `robots.txt` and `humans.txt`
- Static container deployment for initial testing
- Static production preview support using `serve`

#### Image Ratio Calculator

- Image ratio calculator tool
- Original width and height inputs
- Simplified aspect ratio calculation
- New width and height calculations
- Preserve aspect ratio option
- Automatic matching dimension calculation
- Reset button

#### Mailto Encoder

- Mailto encoder tool
- Support for recipient, CC, BCC, subject, and body fields
- Email address validation
- Automatic `mailto:` parameter encoding
- Generated mailto link output
- Copy-to-clipboard support
- Success and error messages

### Changed

- Finalized project name as **Utility Toolbox**
- Finalized tagline as **Small tools you can trust**
- Simplified project structure for the new site
- Updated project documentation to reflect implemented tools
- Updated Privacy Policy to document local processing for the Image Ratio Calculator and Mailto Encoder
- Clarified current and planned browser storage and local image handling
- Updated Node.js requirement to 26.x
- Updated Next.js to 16.5.0
- Updated React and React DOM to 19.3.1
- Updated ESLint to 9.39.5
- Updated Next.js ESLint configuration to 16.5.0
- Updated `.gitignore` for JetBrains IntelliJ IDEA

### Fixed

- Corrected static export routing using `trailingSlash: true`
- Corrected production start command for Next.js static export
- Resolved 19 reported dependency security vulnerabilities through dependency updates