# Installation and Setup

> [Home](Home) | [API Reference](API-Reference) | [Development Guidelines](Development-Guidelines) | [Contributing](Contributing)

This guide provides comprehensive installation and setup instructions for the AICollaborator framework.

## Prerequisites

Before you begin, ensure you have the following requirements:

* macOS 15.0+
* Xcode 16.0+
* Swift 6

## Installation Methods

There are two main methods to install AICollaborator: Swift Package Manager (recommended) and Manual Installation.

### Using Swift Package Manager

Swift Package Manager (SPM) is the recommended method for integrating AICollaborator into your projects.

Add AICollaborator as a dependency in your `Package.swift` file:

```swift
dependencies: [
    .package(url: "https://github.com/noktirnal42/AICollaborator.git", from: "0.1.0")
]
```

Then include it in your target:

```swift
.target(
    name: "YourTarget",
    dependencies: ["AICollaborator"]
)
```

### Manual Installation

For more control over the installation process, you can manually install AICollaborator:

1. Clone the repository:
   ```bash
   git clone git@github.com:noktirnal42/AICollaborator.git
   cd AICollaborator
   ```

2. Build the project:
   ```bash
   swift build
   ```

3. Run tests to verify installation:
   ```bash
   swift test
   ```

## Environment Setup

To fully configure your development environment for AICollaborator:

1. Install required tools:
   ```bash
   xcode-select --install
   ```

2. Set up environment variables:
   ```bash
   export GEMINI_API_KEY="your_api_key_here"
   ```

3. Install additional dependencies:
   ```bash
   brew install gh
   ```

## Verification

To verify that AICollaborator is correctly installed and configured:

1. Run the provided example application:
   ```bash
   swift run AICollaboratorExample
   ```

2. Check that all tests pass:
   ```bash
   swift test
   ```

## Common Issues and Troubleshooting

| Issue | Solution |
|-------|----------|
| Missing Xcode Command Line Tools | Run `xcode-select --install` |
| Package resolution fails | Check network connection and GitHub access |
| Compilation errors | Ensure Swift 6 compatibility mode is enabled |
| Missing API keys | Configure required environment variables |

## Next Steps

* Explore the [API Reference](API-Reference) to understand the available functionality
* Review the [AI Agent Integration Guide](AI-Agent-Integration-Guide) to integrate AI agents
* See the [Project Architecture](Project-Architecture) to understand the framework structure

<!-- AI-SECTION-START -->
```json
{
  "section_type": "installation_guide",
  "requirements": {
    "os": "macOS 15.0+",
    "compiler": "Swift 6",
    "ide": "Xcode 16.0+",
    "dependencies": ["GitHub CLI"]
  },
  "installation_methods": [
    {
      "name": "Swift Package Manager",
      "recommended": true,
      "complexity": "low"
    },
    {
      "name": "Manual Installation",
      "recommended": false,
      "complexity": "medium"
    }
  ],
  "verification_steps": ["swift build", "swift test", "swift run AICollaboratorExample"]
}
```
<!-- AI-SECTION-END -->

