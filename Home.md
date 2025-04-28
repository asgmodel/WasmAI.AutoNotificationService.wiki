Welcome to the WasmAI.AutoNotificationService wiki!


---

# Welcome to the WasmAI.AutoNotificationService Wiki!

Welcome to the official wiki of **WasmAI.AutoNotificationService**! This repository is designed to provide a unified solution for sending notifications through various channels, including Email, SMS, Push notifications, and more. With the `NotifierManager` class, you can easily manage different notification providers in a dynamic and flexible manner.

## Overview

The **WasmAI.AutoNotificationService** library provides a set of services for sending notifications via multiple channels. It supports integrations with various providers such as Email, SMS, and Push notifications. The library is designed to work with different notification models, allowing dynamic interactions with your application's notification system.

### Key Features
- **Dynamic Provider Management**: Easily interact with various notification providers through a single manager.
- **Supports Multiple Notification Types**: Email, SMS, Push, and more.
- **Customizable Models**: Tailor the notification models for your needs, including templates and attachments.
- **Easy Integration**: Integrates seamlessly into your application through simple interfaces and dependency injection.

## Getting Started

To get started, you need to install the `WasmAI.AutoNotificationService` package via NuGet. Here's how you can add it to your project:

### Using NuGet Package Manager

```bash
Install-Package WasmAI.AutoNotificationService
```

### Using .NET CLI

```bash
dotnet add package WasmAI.AutoNotificationService
```

Once installed, you can start integrating the service into your application by configuring the `NotifierManager` to work with different notification providers.

## Features & Documentation

### 1. **NotifierManager**
The core component of this library, `NotifierManager`, allows for easy switching between different notification types (Email, SMS, Push, etc.). It ensures a smooth and dynamic way of sending notifications.

- **Example**: [[NotifierManager Usage](https://chatgpt.com/c/680ebb67-04d0-8007-9c02-517a84262474#notifiermanager-usage)](#notifiermanager-usage)

### 2. **Email Notification**
Email notifications are sent using the `EmailNotifier` class. You can configure email models and templates with attachments.

- **Example**: [[Email Notifications Setup](https://chatgpt.com/c/680ebb67-04d0-8007-9c02-517a84262474#email-notifications-setup)](#email-notifications-setup)

### 3. **SMS Notification**
Send SMS notifications with the `SmsNotifier` class. It handles models and ensures that messages are sent in the correct format.

- **Example**: [[SMS Notifications Setup](https://chatgpt.com/c/680ebb67-04d0-8007-9c02-517a84262474#sms-notifications-setup)](#sms-notifications-setup)

### 4. **Push Notification**
Integrate with push notification services using the `PushNotifier` class.

- **Example**: [[Push Notifications Setup](https://chatgpt.com/c/680ebb67-04d0-8007-9c02-517a84262474#push-notifications-setup)](#push-notifications-setup)

## Contribution Guide

We welcome contributions! If you'd like to improve the library, please follow these steps:

1. Fork the repository.
2. Create a new branch (`git checkout -b feature/new-feature`).
3. Commit your changes (`git commit -am 'Add new feature'`).
4. Push to the branch (`git push origin feature/new-feature`).
5. Open a pull request.

---



This package provides tools for condition checking across different application domains and can be used in conjunction with `AutoNotificationService` for more robust applications.

---

