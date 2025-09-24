# Contributing to GNOME Maps

Thank you for your interest in contributing to GNOME Maps! This document provides guidelines and information about contributing to this project.

## Table of Contents
- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [Running Nightly Builds](#running-nightly-builds)
- [Building Locally](#building-locally)
- [Coding Standards](#coding-standards)
- [Commit Guidelines](#commit-guidelines)
- [Pull Request Process](#pull-request-process)
- [Reporting Bugs](#reporting-bugs)
- [Feature Requests](#feature-requests)

## Code of Conduct

This project follows the GNOME Code of Conduct. By participating, you are expected to uphold this code. Please report unacceptable behavior to the project maintainers.

## Getting Started

1. Fork the repository on Gitlab
2. Clone your fork locally
3. Add the upstream repository as a remote
4. Create a new branch for your changes

## Development Setup

### Prerequisites

- GNOME development environment
- GJS (GNOME JavaScript)
- Meson build system
- Ninja
- GTK4
- libsoup
- libgeoclue
- libgweather
- libchamplain
- geocode-glib

### Building from Source

```bash
meson build
cd build
ninja
ninja install
```

## Running Nightly Builds

GNOME Maps nightly builds can be installed and tested using GNOME's Nightly Flatpak repository.

### Setting up Nightly Flatpak

1. Add the GNOME Nightly repository:
```bash
flatpak remote-add --if-not-exists gnome-nightly https://nightly.gnome.org/gnome-nightly.flatpakrepo
```

2. Install GNOME Maps nightly:
```bash
flatpak install gnome-nightly org.gnome.Maps.Devel
```

3. Run the nightly version:
```bash
flatpak run org.gnome.Maps.Devel
```

### Updating Nightly Builds

To update to the latest nightly build:
```bash
flatpak update org.gnome.Maps.Devel
```

## Building Locally

There are several ways to build and run GNOME Maps locally for development.

### Using GNOME Builder (Recommended)

1. Install GNOME Builder:
```bash
flatpak install flathub org.gnome.Builder
```

2. Clone and open the project:
- Open GNOME Builder
- Click "Clone Repository"
- Enter: https://gitlab.gnome.org/GNOME/gnome-maps.git
- Click "Clone"

3. Click the "Run" button to build and run the application

### Using Traditional Build System

1. Clone the repository:
```bash
git clone https://gitlab.gnome.org/GNOME/gnome-maps.git
cd gnome-maps
```

2. Configure the build:
```bash
meson setup builddir
cd builddir
```

3. Build the application:
```bash
meson compile
```

4. Install locally (optional):
```bash
meson install
```

5. Run without installing:
```bash
./src/org.gnome.Maps
```

### Using Flatpak Builder

1. Install Flatpak Builder:
```bash
flatpak install flathub org.flatpak.Builder
```

2. Build the Flatpak:
```bash
flatpak-builder --user --force-clean build-dir org.gnome.Maps.json
```

3. Install the built Flatpak:
```bash
flatpak-builder --user --install --force-clean build-dir org.gnome.Maps.json
```

### Development Tips

- Use `G_DEBUG=fatal-warnings` to catch critical warnings during development
- Enable debug output: `MAPS_DEBUG=1 ./src/org.gnome.Maps`
- Use `GJS_DEBUG_OUTPUT=stderr` for JavaScript debug output
- For UI development, use the GTK Inspector (press Ctrl+Shift+D or Ctrl+Shift+I)

## Coding Standards

- Follow the GNOME JavaScript style guidelines
- Use 4 spaces for indentation
- Write clear, descriptive commit messages
- Add comments for complex logic
- Include JSDoc documentation for public APIs
- Write unit tests for new functionality

## Commit Guidelines

- Use present tense ("Add feature" not "Added feature")
- Use imperative mood ("Move cursor to..." not "Moves cursor to...")
- Limit the first line to 72 characters
- Reference issues and pull requests in the commit message
- Structure your commits logically
- Keep commits focused and atomic

Example commit message:
```
mapView: Add offline map caching support

Implement local storage for map tiles to support offline usage.

This change includes:

- Cache management system
- Tile download mechanism
- Storage cleanup routine

Fixes #123
```

## Pull Request Process

1. Update the README.md with details of changes if needed
2. Update the documentation if you're changing functionality
3. Add tests for new features
4. Ensure the test suite passes
5. Get at least one code review from a maintainer
6. Update your PR based on review feedback

## Reporting Bugs

When reporting bugs, please include:

- A clear and descriptive title
- Detailed steps to reproduce the bug
- Expected behavior
- Actual behavior
- Screenshots if applicable
- Your environment details
  - OS version
  - GNOME Maps version
  - Relevant hardware information

## Feature Requests

Feature requests are welcome! Please provide:

- A clear and detailed description of the feature
- The use case and benefits
- Possible alternatives you've considered
- Any additional context or screenshots

## Communication

- Join the GNOME Maps channel on Matrix
- Subscribe to the mailing list
- Follow the project blog
- Join discussions on the GNOME Discourse

## License

By contributing to GNOME Maps, you agree that your contributions will be licensed under the same license as the project (GPL-2.0+).

---
Last updated: 2025-01-10
