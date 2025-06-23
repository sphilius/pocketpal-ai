# PocketPal AI 📱🚀

PocketPal AI is a pocket-sized AI assistant powered by small language models (SLMs) that run directly on your phone. Designed for both iOS and Android, PocketPal AI lets you interact with various SLMs without the need for an internet connection. Your privacy is fully protected as all processing happens entirely on-device — your conversations, prompts, and data never leave your phone or get stored on external servers.

> **Note on Privacy**: The only data that may leave your device is what you explicitly choose to share: benchmark results (if you opt to contribute to the leaderboard) and any feedback you voluntarily submit through the app.

## Table of Contents

- [PocketPal AI 📱🚀](#pocketpal-ai-)
  - [Table of Contents](#table-of-contents)
  - [📰 News & Announcements](#-news--announcements)
  - [Features](#features)
  - [Installation](#installation)
    - [iOS](#ios)
    - [Android](#android)
  - [Usage](#usage)
    - [Downloading a Model](#downloading-a-model)
    - [Loading a Model](#loading-a-model)
    - [Chatting with the model](#chatting-with-the-model)
    - [Copying Text](#copying-text)
    - [Message Editing](#message-editing)
    - [Using Pals](#using-pals)
    - [Benchmarking](#benchmarking)
    - [Setup Hugging Face Access Token](#setup-hugging-face-access-token)
    - [Send Feedback](#send-feedback)
  - [Development Setup](#development-setup)
    - [Prerequisites](#prerequisites)
    - [Getting Started](#getting-started)
    - [Scripts](#scripts)
  - [Contributing](#contributing)
    - [Quick Start for Contributors](#quick-start-for-contributors)
  - [Repository Insights & Current Status (Automated Analysis - July 10, 2024)](#repository-insights--current-status-automated-analysis---july-10-2024)
    - [Analysis Summary: PocketPal AI Overview](#analysis-summary-pocketpal-ai-overview)
    - [Relevance to Key User Domains](#relevance-to-key-user-domains)
    - [Developer Note: Test Environment Status](#developer-note-test-environment-status)
    - [Recommended Next Steps](#recommended-next-steps)
  - [Roadmap](#roadmap)
  - [License](#license)
  - [Contact](#contact)
  - [Acknowledgements](#acknowledgements)

## 📰 News & Announcements
- **🔒 HF Token Authentication (v1.9.0, Apr, 2025)**: Access gated models from Hugging Face with your authentication token.
- **🌐 Localization Support (v1.8.16, Apr, 2025)**: PocketPal AI now supports multiple languages (At the moment Japanese and Chinese).
- **📱 iPad Support (v1.8.12, Mar, 2025)**: Full support for iPad devices including landscape orientation.
- **👤 Pals Feature (v1.8.0, Feb, 2025)**: Create and chat with personalized AI assistants with different personalities.
- **🔍 Benchmarking Tool (v1.6.1, 2024)**: Test and compare model performance with the built-in benchmarking feature.
- **🎨 New Icon Alert (Nov 2024)**: PocketPal AI has a fresh new look! Huge thanks to **[Chun Te Lee](https://github.com/Reeray)** for the design! [Read more](https://github.com/a-ghorbani/pocketpal-ai/discussions/102).
- **🚀 Hugging Face Public Hub Integration (v1.5, Nov 2024)**: PocketPal AI now integrates with the Hugging Face model Hub! Browse, download, and run models directly from the Hugging Face Hub within the app. [Read more](https://github.com/a-ghorbani/pocketpal-ai/discussions/104)

## Features

- **Offline AI Assistance**: Run language models directly on your device without internet connectivity.
- **Model Flexibility**: Download and swap between multiple SLMs, including Danube 2 and 3, Phi, Gemma 2, and Qwen.
- **Auto Offload/Load**: Automatically manage memory by offloading models when the app is in the background.
- **Inference Settings**: Customize model parameters like system prompt, temperature, BOS token, and chat templates.
- **Real-Time Performance Metrics**: View tokens per second and milliseconds per token during AI response generation.
- **Message Editing**: Edit your messages and retry AI generation.
- **Personalized Pals**: Create different AI personalities with customized settings.
- **Background Downloads**: Continue downloading models while using other apps (iOS).
- **Screen Awake During Inference**: Keep your screen on while the AI is generating responses.
- **Multi-device Support**: Optimized for both phones and tablets, including iPad.
- **Localization**: Use the app in your preferred language.
- **Hugging Face Integration**: Access both public and gated models with authentication.

## Installation

### iOS

Download PocketPal AI from the App Store:

[**Download on the App Store**](https://apps.apple.com/us/app/pocketpal-ai/id6502579498)

### Android

Get PocketPal AI on Google Play:

[**Get it on Google Play**](https://play.google.com/store/apps/details?id=com.pocketpalai)

## Usage

### Downloading a Model

1. Open the app and tap the **Menu** icon (☰).
2. Navigate to the **Models** page.
3. Choose a model from the list and tap **Download**.
4. Or tap the + button to add models from Hugging Face or locally downloaded ones.
5. If you select "Add from Hugging Face", you can search GGUF models directly on HF and select any quantization that fits your device (memory and storage).
6. You can then download it immediately or bookmark it for later.

<img src="assets/images and logos/Download_models.png" alt="Download Models Screenshot" width="100%">

### Loading a Model

- After downloading, tap **Load** next to the model to load it to memory.
- You can also load a model directly within the chat page using the chevron icon on the left side of the chat input.

### Chatting with the model 

1. Ensure a model is loaded.
2. Navigate to the **Chat** page from the menu.
3. Start conversing with your AI assistant!
4. The screen will stay awake during inference and deactivate when idle.
5. You can select and load models using the chevron icon on the left side of the chat input.

<img src="assets/images and logos/Chat.png" alt="Chat Screenshot" width="83%">

### Copying Text

- **Copy Entire Response**: Tap the copy icon at the bottom of the AI's response bubble.
- **Copy Specific Paragraph**: Long-press on a paragraph to copy its content.

*Note*: Preserving text formatting while copying is currently limited. We're working on improving this feature.

### Message Editing

1. Long-press on any of your messages to edit them.
2. After editing, the AI will regenerate its response based on your changes.
3. Use the retry option to get a new response without changing your message.
4. You can also retry generation using a different model for comparison or better results.

### Using Pals

1. Create personalized AI assistants with different personalities and settings.
2. PocketPal offers two different pal types:
   - **Assistant Pal**: Select a default model, set a system prompt (manually or generated by another AI), and customize chat text input color.
   - **Roleplay Pal**: Similar to Assistant Pal plus additional settings for location, AI's role, and other contextual parameters.
3. Select a Pal using the Pal picker in the chat page to quickly switch between different personas.

<div style="margin-top: 30px; margin-bottom: 30px;">
  <img src="assets/images and logos/Pals.png" alt="Assistant Pal Screenshot" width="100%">
  <p><em>An example of creating a cocktail recipe assistant</em></p>
</div>

<div style="margin-top: 30px; margin-bottom: 30px;">
  <img src="assets/images and logos/Roleplay.png" alt="Roleplay Pal Screenshot" width="33%">
  <p><em>Setting up a roleplay pal with custom parameters</em></p>
</div>

<div style="margin-top: 30px; margin-bottom: 30px;">
  <img src="assets/images and logos/Pals-AI_generates_system_prompt.png" alt="AI-Generated System Prompt" width="16%">
  <p><em>Using AI to generate system prompts for your pals</em></p>
</div>

### Benchmarking

1. Navigate to the Benchmarking page.
2. Run performance tests on your models to compare speed and efficiency.
3. View detailed metrics like tokens per second and memory usage.
4. Share your benchmark results and compare with other devices on the [PocketPal AI Phone Leaderboard](https://huggingface.co/spaces/a-ghorbani/ai-phone-leaderboard).

<img src="assets/images and logos/Benchmark.png" alt="Benchmark Screenshot" width="100%">

### Setup Hugging Face Access Token

Access gated models from Hugging Face by setting up your authentication token:

1. First, get an access token from your Hugging Face account:
   - Refer to the [HF Security Tokens documentation](https://huggingface.co/docs/hub/en/security-tokens)

   <img src="assets/images and logos/Get_token_from_HF.png" alt="Get Token from Hugging Face" width="1000%">

2. In PocketPal AI:
   - Navigate to the Settings page
   - Tap on "Set Token"
   - Paste your personal access token in the text input
   - Save

   <img src="assets/images and logos/Token_in_pocketpal.png" alt="Token Setup in PocketPal" width="66%">

### Send Feedback

Share your thoughts directly from the app:

1. Navigate to the App Info page
2. Tap on "Sharing your thoughts" 
3. Type in whatever you'd like to share, from feature requests to suggestions
4. Hit "Submit Feedback"

<img src="assets/images and logos/Send_Feedback.png" alt="Send Feedback Screenshot" width="50%">

## Development Setup

Interested in contributing or running the app locally? Follow the steps below.

### Prerequisites

- **Node.js** (version 18 or higher)
- **Yarn**
- **React Native CLI**
- **Xcode** (for iOS development)
- **Android Studio** (for Android development)

### Getting Started

1. **Fork and Clone the Repository**

   ```bash
   git clone https://github.com/a-ghorbani/pocketpal-ai
   cd pocketpal-ai
   ```

2. **Install Dependencies**

   ```bash
   yarn install
   ```

3. **Install Pod Dependencies (iOS Only)**

   ```bash
   cd ios
   pod install
   cd ..
   ```

4. **Run the App**

   - **iOS Simulator**

     ```bash
     yarn ios
     ```

   - **Android Emulator**

     ```bash
     yarn android
     ```

### Scripts

- **Start Metro Bundler**

  ```bash
  yarn start
  ```

- **Clean Build Artifacts**

  ```bash
  yarn clean
  ```

- **Lint and Type Check**

  ```bash
  yarn lint
  yarn typecheck
  ```

- **Run Tests**

  ```bash
  yarn test
  ```

## Contributing

We welcome all contributions! Please read our [Contributing Guidelines](CONTRIBUTING.md) and [Code of Conduct](./CODE_OF_CONDUCT.md) before you start.

### Quick Start for Contributors

1. **Fork the Repository**
2. **Create a New Branch**

   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make Your Changes**
4. **Test Your Changes**

   - **Run on iOS**

     ```bash
     yarn ios
     ```

   - **Run on Android**

     ```bash
     yarn android
     ```

5. **Lint and Type Check**

   ```bash
   yarn lint
   yarn typecheck
   ```

6. **Commit Your Changes**

   - Follow the Conventional Commits format:

     ```bash
     git commit -m "feat: add new model support"
     ```

7. **Push and Open a Pull Request**

   ```bash
   git push origin feature/your-feature-name
   ```

## Repository Insights & Current Status (Automated Analysis - July 10, 2024)

This section provides an overview of the PocketPal AI repository based on an automated analysis conducted on the date specified, along with notes on the test environment status at that time.

### Analysis Summary: PocketPal AI Overview

PocketPal AI is a cross-platform (iOS and Android) mobile application built with React Native. Its primary mission is to offer a **privacy-centric AI assistant experience by running Small Language Models (SLMs) directly on the user's device.** This on-device processing ensures user data, prompts, and conversations remain private and generally do not require an internet connection for core AI interactions.

**Key Features:**
*   **On-Device LLM Inference:** Utilizes `llama.rn` (bindings for `llama.cpp`) to execute SLMs locally.
*   **Model Management:** Allows users to download, load, and switch between various SLMs (GGUF format), including integration with Hugging Face.
*   **Chat Interface:** Provides a standard UI for users to interact with the loaded AI models.
*   **"Pals" Personalization:** Enables creation of customized AI personas ("Pals") with specific system prompts and settings (e.g., Assistant Pal, Roleplay Pal).
*   **Customizable AI Behavior:** Users can adjust inference parameters (temperature, system prompts, etc.).
*   **Performance Benchmarking:** Includes tools to measure model performance on-device.
*   **Privacy & Offline First:** Emphasizes local data processing.

**Core Technology Stack:**
*   **Framework:** React Native
*   **Local LLM Execution:** `@pocketpalai/llama.rn`
*   **State Management:** MobX (`mobx`, `mobx-react`, `mobx-persist-store`)
*   **Local Database:** WatermelonDB (`@nozbe/watermelondb`)
*   **Navigation:** React Navigation
*   **UI Components:** React Native Paper
*   **Testing:** Jest

### Relevance to Key User Domains

For users with interests in specific domains, PocketPal AI offers notable applications:

*   **Creative Endeavors:** Highly beneficial for writers, game developers, and storytellers. The "Pals" feature can be used for:
    *   Interactive narrative development and character dialogue.
    *   Brainstorming plot points and overcoming creative blocks.
    *   Prototyping interactions for narrative-driven experiences.

*   **Technical Exploration (AI/LLMs):** A practical tool for:
    *   Hands-on experimentation with various on-device Small Language Models (SLMs) in GGUF format.
    *   Benchmarking SLM performance on actual mobile hardware.
    *   Understanding the integration of `llama.rn` for local LLM execution in a React Native environment.

*   **Educational Applications:** Offers significant potential for:
    *   Creating personalized AI "Tutor Pals" for various subjects, adapting to different learning paces.
    *   Supporting learning for individuals who benefit from interactive, private, and non-judgmental educational tools.
    *   Privately exploring and getting explanations of complex topics across diverse fields of study.

*   **Personal Growth & Privacy-Focused Tasks:**
    *   A private space for AI-assisted journaling or self-reflection using custom Pals.
    *   Exploring sensitive topics or brainstorming personal ideas (e.g., initial financial thoughts) without data leaving the device.

*   **Workflow Automation (Indirect Relevance):**
    *   While primarily a standalone application, it can serve as a tool for brainstorming automation logic or ideas.
    *   The codebase can be a reference for understanding how to embed on-device SLMs in mobile components, which could be part of larger automated systems if local AI processing on a mobile device is required.

The on-device, privacy-first, and customizable nature of PocketPal AI is its primary strength when considering these applications.

### Developer Note: Test Environment Status

During a recent automated analysis and attempt to run the existing test suite (`yarn test`) within a sandboxed environment (as of July 10, 2024), the following issue was encountered:

*   **Error:** `Preset react-native not found relative to rootDir /app.` (This error persisted even when explicitly setting the preset path in `jest.config.js`).
*   **Probable Root Cause:** Further investigation (e.g., `ls node_modules/react-native/`) indicated that the `node_modules/react-native/` directory within the test environment appeared to be empty or was otherwise inaccessible. This prevents Jest from loading the required `react-native` preset.
*   **Implication:** The test suite could not be executed successfully under these conditions. The issue does not seem to stem from the `jest.config.js` file itself but rather from the availability of dependencies in the execution environment.

This note is included to provide transparency for developers who may encounter similar issues when setting up the project in a new or sandboxed environment. Ensuring that all dependencies, particularly `react-native` and its associated files, are correctly installed and accessible within the `node_modules` directory is crucial for the test suite to operate.

### Recommended Next Steps

Based on the repository analysis and the test environment status noted above, here are some recommendations:

**For Repository Maintainers/Contributors:**

1.  **Verify Dependency Installation in CI/Fresh Environments:** Review CI setup and instructions for new developers to ensure the `yarn install` process (or equivalent) reliably populates the `node_modules` directory, making all necessary files (like `node_modules/react-native/jest-preset.js`) available.
2.  **Robust Test Setup Documentation:** Consider adding a small section to the development setup guide on troubleshooting common Jest environment issues, or confirming expected file structures post-installation if this problem proves common.
3.  **Consider a `postinstall` Check (Optional):** For critical dependencies like `react-native`'s Jest preset, a simple `postinstall` script could check for the presence of key files and warn the developer if they are missing, potentially saving debugging time.

**For New Developers Setting Up the Project:**

1.  **Ensure Complete Dependency Installation:** After cloning, run `yarn install` and ensure it completes without errors. Pay attention to any warnings related to peer dependencies or optional dependencies.
2.  **Verify `node_modules` Integrity:** If you encounter issues running `yarn test` (specifically "preset not found" errors), manually check if `node_modules/react-native/jest-preset.js` exists. If not, your dependency installation may be incomplete or corrupted. Try removing `node_modules` and `yarn.lock` and running `yarn install` again.
3.  **Consult Existing Issues:** Check the project's GitHub Issues for any similar reported problems or solutions.

**For Users Exploring This Analysis:**

1.  **Local Environment First:** If you intend to develop or experiment with this codebase, prioritize setting up a stable local development environment where all dependencies are correctly installed and `yarn test` passes. This will form a reliable baseline.
2.  **Focus on Core Functionality:** The core application logic (on-device LLM interaction, UI, etc.) is extensive and offers many areas for exploration, independent of the initial test environment hiccup noted in this analysis.

---

## Roadmap

- **New Models**: Add support for more tiny LLMs.
- **UI/UX Enhancements**: Continue improving the overall user interface and user experience.
- **Improved Documentation**: Enhance the documentation of the project.
- **Performance Optimization**: Further optimize performance across different device types.
- **More Languages**: Add support for additional languages through localization.
- **Enhanced Error Handling**: Improve error handling and recovery mechanisms.

Feel free to open issues to suggest features or report bugs.

## License

This project is licensed under the [MIT License](LICENSE).

## Contact

For questions or feedback, please open an issue.

## Acknowledgements

PocketPal AI is built using the amazing work from:

- **[llama.cpp](https://github.com/ggerganov/llama.cpp)**: Enables efficient inference of LLMs on local devices.
- **[llama.rn](https://github.com/mybigday/llama.rn)**: Implements llama.cpp bindings into React Native.
- **[React Native](https://reactnative.dev/)**: The framework powering the cross-platform mobile experience.
- **[MobX](https://mobx.js.org/)**: State management library that keeps the app reactive and performant.
- **[React Native Paper](https://callstack.github.io/react-native-paper/)**: Material Design components for the UI.
- **[React Navigation](https://reactnavigation.org/)**: Routing and navigation for the app's screens.
- **[Gorhom Bottom Sheet](https://github.com/gorhom/react-native-bottom-sheet)**: Powers the smooth bottom sheet interactions throughout the app.
- **[@dr.pogodin/react-native-fs](https://github.com/birdofpreyru/react-native-fs)**: File system access that enables model download and management.

And many other open source libraries that make this project possible!

---

Happy exploring! 🚀📱✨
