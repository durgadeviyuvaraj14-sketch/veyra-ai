Veyra AI

**Your Personal AI Companion**

Veyra AI is a personal AI companion application designed to bring everyday assistance into one place. It provides an interactive interface for AI-powered conversations and personal organization.

Features

- **AI Chat:** Interact with an AI assistant using a supported AI provider.
- **Multiple AI Providers:** Configure supported providers using your own API key.
- **Learning Support:** Use the assistant for study-related conversations.
- **Personal Planning:** Organize tasks, goals, and daily activities.
- **Memory:** Save and manage selected personal information.
- **Tarot:** Explore tarot-based reflective interactions.
- **Finance:** Access finance-related educational assistance.

Technologies Used

- HTML
- CSS
- JavaScript
- Browser Local Storage
- AI provider APIs

Getting Started

1. Clone or download this repository.
2. Open `index.html` in a supported web browser.
3. Navigate to the AI settings.
4. Select a supported AI provider.
5. Enter your own API key, where required.
6. Connect and start using the application.

Security and Privacy

- API keys are provided by the user.
- Application state is stored locally in browser Local Storage.
- API keys are currently stored as part of the locally persisted application state and are not encrypted.
- Conversations sent to remote AI providers may leave the user's device.
- The current prototype does not implement native Android secure storage, biometric authentication, or PIN-based protection.

Important: Do not use sensitive personal information or production API keys in an environment that has not been security-reviewed.

 Project Status

Prototype / Under Development

License

To be determined.

Security Assessment — Initial Findings

The application has undergone an initial source-code security review.

Observations
- No hardcoded Groq API key was identified during the source review.
- User-provided API keys are stored in browser Local Storage as part of the application state.
- API keys are not encrypted at rest.
- API keys are excluded from application backups.
- User messages and enabled personal context may be transmitted to external AI providers.
- The application supports local Demo and WebLLM modes.

Known Limitations
- No backend authentication system.
- No native Android secure credential storage.
- No biometric or PIN-based application protection in the current prototype.
- Browser Local Storage requires additional security protections.

Assessment Status
Initial source-code review completed. Further dynamic testing and remediation are pending.
