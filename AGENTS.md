# AI Agent Activity Log

This file tracks significant changes and improvements made to the vscode-containers repository by AI agents or automated processes.

## 2025-11-13: Infrastructure Modernization

### Build System & Engineering Updates
- **Migrated to @microsoft/vscode-azext-eng package** ([#261](https://github.com/microsoft/vscode-containers/pull/261))
  - Added new Azure Pipelines configuration for 1ES (One Engineering System)
  - Implemented comprehensive build pipeline with main branch and release branch triggers
  - Added scheduled nightly builds for continuous integration
  - Integrated MicroBuild signing for extension artifacts
  - Set up credential scanning, policy checking, and security compliance workflows
  - Added GitHub workflows for automated issue management (info-needed closer, issue locker)
  - Configured extension signing project with proper authentication

### Project Configuration
- Added `.nvmrc` for Node.js version management
- Configured VS Code test runner with `.vscode-test.mjs`
- Enhanced workspace settings for better developer experience
- Updated ESLint configuration with modern flat config format
- Improved build tooling with esbuild integration

### Compliance & Security
- Added CredScan suppressions configuration
- Configured PoliCheck exclusions for policy compliance
- Set up TSA (Threat and Source Analysis) options
- Enhanced `.gitignore` and `.gitattributes` for better version control

---

## About This Extension

The **Container Tools** extension (formerly Docker extension) makes it easy to build, manage, and deploy containerized applications from Visual Studio Code. Key features include:

- Support for multiple container runtimes (Docker, Podman)
- IntelliSense for Dockerfiles and Compose files
- Container Explorer for managing containers, images, volumes, and networks
- One-click debugging for Node.js, Python, and .NET applications
- Integration with Azure Container Registry and Azure App Service
- GitHub Copilot integration for container management
- Docker Compose support with subset selection

### Recent Major Features (2.3.0 - Nov 2025)
- **Copilot Tools**: AI-powered container management through chat interface
- **"Ask Copilot" Context Menu**: Quick access to Copilot assistance for containers and images
- **Containerfile Support**: Recognition of `Containerfile` as an alternative to `Dockerfile`
- **Enhanced Windows Containers**: Updated to `-nanoserver-ltsc2022` base images

---

*Last updated: 2025-11-13*
