Welcome to the ziplang wiki!
# ZipLang Wiki

**Welcome to ZipLang!**

ZipLang is a community-driven programming environment designed to make creating, managing, sharing, and packaging projects easier.

Our goal is to let developers work with multiple programming languages through one simple workflow, powered by GitHub and local tools.

## What is ZipLang?

ZipLang provides:

- **CLI:** Create, check, run, and manage projects.
- **Local Workspace:** Browse and edit project files through your browser.
- **GitHub Import:** Import public GitHub repositories without requiring a GitHub account.
- **Multi-language branches:** Organize files from different programming languages.
- **Package Manager:** Discover, install, and verify community packages.
- **Local Preview:** Preview project interfaces on localhost or your private Wi-Fi network.
- **Secure Pack:** Encrypt and decrypt files using ZipLang's secure container format.

## Getting Started

### Requirements

- Windows 10 or later.
- .NET 10 SDK.
- Internet connection for GitHub imports and community packages.

### Install ZipLang

Open CMD and run:

```cmd
git clone https://github.com/idkshdcs/ziplang.git
cd ziplang
```

Start the local workspace:

```cmd
ziplang-start.bat
```

Open your browser:

```text
http://127.0.0.1:4783
```

### Create your first project

```cmd
new-project.bat HelloWorld
cd HelloWorld
```

Check your ZipLang source:

```cmd
..\ziplang.bat check main.zl
```

Preview your project:

```cmd
..\ziplang.bat preview main.zl
```

## Package Manager

Search for community packages:

```cmd
ziplang pkg search
```

View package information:

```cmd
ziplang pkg info PACKAGE_NAME
```

Install a package:

```cmd
ziplang pkg install PACKAGE_NAME
```

Verify an installed or registered package:

```cmd
ziplang pkg verify PACKAGE_NAME
```

List packages:

```cmd
ziplang pkg list
```

Remove a package registration:

```cmd
ziplang pkg remove PACKAGE_NAME
```

Package verification checks structural integrity and records a content fingerprint. It is not a malware scan or a guarantee that a package is safe.

## GitHub Import

Import a public GitHub project using its repository URL.

Public repositories do not require GitHub authentication. Private repositories require an appropriate personal access token.

## Local Preview

Preview a project locally:

```cmd
ziplang preview main.zl
```

For private Wi-Fi network access:

```cmd
ziplang preview main.zl --lan
```

LAN preview uses a temporary access token. Use it only on a trusted private network. It uses HTTP, not HTTPS.

## Secure Pack

Encrypt a file:

```cmd
ziplang secure-pack input.zip output.zlp
```

Decrypt it:

```cmd
ziplang secure-unpack output.zlp restored.zip
```

ZipLang uses authenticated encryption for its `.zlp` container.

## Community

ZipLang is designed to grow through community contributions.

You can help by:

- Creating and sharing packages.
- Reporting bugs.
- Improving documentation.
- Contributing code through GitHub pull requests.
- Suggesting new language and UI features.

Repository:

https://github.com/idkshdcs/ziplang

## Project Status

ZipLang is under active development. Some features and APIs may change between versions.

Always check the repository and its latest releases for updates.

**Build with ZipLang. Share with the community.**