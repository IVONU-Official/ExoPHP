<div align="center">
   <img src="https://exophp.ivonu.com/assets/img/logo.png" alt="ExoPHP Logo" width="auto" height="120"/>
  
  # ExoPHP Framework
  
  ### The Ultimate Cross-Platform Desktop Framework for PHP Developers
  
  ![Version](https://img.shields.io/badge/version-1.0.0-2979FF?style=for-the-badge)
  ![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-1e99d3?style=for-the-badge)
  ![Security](https://img.shields.io/badge/Security-YAK%20Pro%20Protected-258def?style=for-the-badge)
</div>

# ExoPHP

**Build Cross-Platform Desktop Applications with PHP**

ExoPHP is a modern desktop application framework that enables PHP developers to create secure, lightweight and native-feeling desktop applications using PHP and web technologies.

Instead of learning a new programming language, developers can leverage their existing PHP, HTML, CSS and JavaScript skills to build desktop software for Windows and Linux.

---

## Features

### Cross-Platform Deployment

Build applications for:

* Windows 10/11 (64-bit)
* Linux (Debian/Ubuntu)
* Linux (Fedora/RHEL)

### Native Desktop Experience

ExoPHP uses lightweight native webviews to deliver fast startup times and efficient resource usage.

### Portable PHP Runtime

Applications include their own PHP runtime, eliminating the need for end users to install PHP, Apache, Nginx or any additional dependencies.

### Source Code Protection

ExoPHP integrates code protection during packaging using:

* YAK Pro PHP Obfuscator

### Framework Agnostic Frontend

Use your preferred frontend stack:

* HTML
* CSS
* JavaScript
* React
* Vue
* Angular
* Svelte
* Bootstrap
* Tailwind CSS

---

## Quick Start

### Create a Project

```bash
exophp create MyApp
```

### Run in Development Mode

```bash
exophp run
```

### Build for Distribution

```bash
exophp build
```

---

## Example Project Structure

```text
MyApp/
├── app.json
├── index.php
├── script.js
├── style.css
├── icon.png
└── bin/
    └── php
```

---

## Configuration Example

```json
{
  "title": "My ExoPHP App",
  "description": "A professional desktop application built with ExoPHP",
  "version": "1.0.0",
  "icon": "icon.png",
  "window": {
    "width": 1000,
    "height": 800,
    "resizable": true
  },
  "php": {
    "port": null,
    "bin": "bin/php"
  }
}
```

---

## Why ExoPHP?

* Build desktop software using PHP
* No user-side PHP installation required
* Lightweight native webviews
* Secure application packaging
* Cross-platform deployment
* Familiar web development workflow
* Fast development cycle

---

## Documentation

Complete documentation is available at:

https://exophp.ivonu.com/docs

---

## Downloads

Download the latest release from:

https://exophp.ivonu.com/#downloads

---


## Powered By

<a href="https://ivonu.com">IVONU</a>
