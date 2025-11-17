# PocketPal AI - Repository Status Update

**Generated:** November 17, 2025
**Current Version:** 1.10.7
**Status:** Active Development

## Executive Summary

PocketPal AI is a mature, production-ready mobile application (iOS & Android) that enables users to run Small Language Models (SLMs) entirely on their phones without internet connectivity. The app prioritizes privacy by performing all AI processing on-device, with no data leaving the phone except explicitly shared benchmark results or user feedback.

The project is actively maintained with regular feature releases, strong development practices, comprehensive testing (86 test files, 60% coverage threshold), and automated CI/CD pipelines. The codebase is well-structured, follows modern React Native patterns, and demonstrates professional software engineering practices.

---

## Project Purpose

**PocketPal AI** democratizes access to AI by making it:
- **Private:** All processing happens on-device; conversations never leave your phone
- **Accessible:** Run AI without internet connectivity
- **Flexible:** Support for multiple models and personalized AI assistants
- **Open:** MIT-licensed, community-driven development

### Core Value Proposition
Enable anyone to run powerful language models on their personal devices while maintaining complete privacy and control over their data.

---

## Repository Contents

### Technology Stack

**Core Framework:**
- React Native 0.76.3 (TypeScript 5.0.4)
- Node.js >=18 requirement
- Yarn package manager

**State Management & Data:**
- MobX 6.12.3 - Reactive state management
- WatermelonDB 0.28.0 - SQLite database with JSI support
- mobx-persist-store - State persistence

**AI/ML:**
- @pocketpalai/llama.rn 0.6.0-rc.5 - llama.cpp bindings for React Native
- Enables on-device inference with GPU acceleration (Metal on iOS)

**UI Libraries:**
- React Native Paper 5.12.5 - Material Design components
- React Navigation 6.x - Navigation (drawer, stack, bottom tabs)
- @gorhom/bottom-sheet 5.0.6 - Bottom sheet interactions
- react-native-reanimated 3.16.3 - Animations
- react-native-marked 6.0.4 - Markdown rendering

**Key Dependencies:**
- @dr.pogodin/react-native-fs - File system access for downloads
- axios 1.8.2 - HTTP client for Hugging Face API
- chat-formatter 0.3.4 - Chat template formatting
- react-native-vision-camera 4.6.4 - Vision model support
- react-native-keychain 10.0.0 - Secure HF token storage
- @react-native-firebase - App check and analytics

**Development Tools:**
- Jest 29.6.3 - Testing (60% coverage threshold)
- ESLint, Prettier - Code quality
- Husky, commitlint - Git hooks and conventional commits
- Fastlane - Automated deployment

### Directory Structure

```
pocketpal-ai/
├── src/                          # Main source code
│   ├── api/                      # API integrations (HF, benchmark, feedback)
│   ├── assets/                   # Fonts and icons
│   ├── components/               # 56 reusable UI components
│   │   ├── ChatView/             # Main chat interface
│   │   ├── Bubble/               # Message bubbles with markdown
│   │   ├── CompletionSettings/   # LLM parameter controls
│   │   ├── DatabaseMigration/    # JSON to SQLite migration UI
│   │   └── ...                   # 52+ more components
│   ├── config/                   # Configuration (URLs)
│   ├── database/                 # WatermelonDB setup
│   │   └── models/               # DB models (ChatSession, Message, etc.)
│   ├── hooks/                    # Custom React hooks
│   ├── repositories/             # Data access layer
│   ├── screens/                  # App screens
│   │   ├── ChatScreen/           # Chat interface
│   │   ├── ModelsScreen/         # Model management + HF integration
│   │   ├── PalsScreen/           # Personalized AI assistants
│   │   ├── BenchmarkScreen/      # Performance testing
│   │   ├── SettingsScreen/       # App settings
│   │   ├── AboutScreen/          # Info & feedback
│   │   └── DevToolsScreen/       # Debug tools (__DEV__ only)
│   ├── services/                 # Business logic
│   │   └── downloads/            # Download management
│   ├── store/                    # MobX stores (8 stores, ~4,013 lines)
│   │   ├── ModelStore.ts         # Model loading & inference (2,134 lines)
│   │   ├── ChatSessionStore.ts   # Chat management (728 lines)
│   │   ├── HFStore.ts            # Hugging Face integration (325 lines)
│   │   ├── PalStore.ts           # Pals management (104 lines)
│   │   ├── UIStore.ts            # UI preferences (146 lines)
│   │   ├── BenchmarkStore.ts     # Benchmarking (56 lines)
│   │   └── FeedbackStore.ts      # User feedback (57 lines)
│   └── utils/                    # Utilities and types
├── android/                      # Android native code
├── ios/                          # iOS native code
├── assets/                       # Images, logos, screenshots
├── docs/                         # Documentation
├── .github/                      # CI/CD workflows
│   ├── workflows/
│   │   ├── ci.yml                # Continuous integration
│   │   └── release.yml           # Automated releases
│   └── ISSUE_TEMPLATE/           # Issue templates
├── __tests__/                    # Test files (86 test files)
└── __mocks__/                    # Jest mocks

Statistics:
- Total TypeScript/TSX files: 392
- Test files: 86
- UI Components: 56
- Stores: 8 (4,013 total lines)
- Database Models: 4
```

### Key Features Implemented

1. **Offline AI Chat** ✅
   - Full LLM inference on-device via llama.cpp
   - Real-time performance metrics (tokens/sec, ms/token)
   - Message editing and retry functionality
   - Markdown rendering with code blocks
   - Copy text (full response or paragraph)

2. **Model Management** ✅
   - Download models from Hugging Face Hub
   - Support for GGUF format
   - Model loading/unloading
   - Auto offload when app backgrounds
   - GPU layer configuration (Metal on iOS)
   - mmproj auto-download for vision models

3. **Pals System** ✅
   - Personalized AI assistants
   - Assistant Pals: Custom system prompts, default models
   - Roleplay Pals: Additional context parameters
   - AI-generated system prompts
   - Quick switching via pal picker
   - Includes "Lookie Pal" for vision tasks

4. **Hugging Face Integration** ✅
   - Browse and search GGUF models
   - Direct downloads from HF Hub
   - Bookmark models
   - Authentication for gated models (v1.9.0)
   - Secure token storage via Keychain

5. **Benchmarking** ✅
   - Performance testing
   - Metrics: tokens/sec, memory usage
   - Leaderboard integration
   - Share results publicly (opt-in)

6. **Vision Support** ✅
   - Image input for vision models
   - Camera integration
   - Image picker
   - Opt-out option (v1.10.6)
   - Automatic mmproj handling

7. **Multi-language Support** ✅
   - Localization framework
   - Japanese (ja)
   - Chinese (zh)
   - English (default)

8. **Platform Optimization** ✅
   - iPad support with landscape mode (v1.8.12)
   - Phone optimization
   - Responsive layouts

9. **Data Management** ✅
   - SQLite persistence via WatermelonDB
   - Chat session import/export
   - Backup and restore (Android v1.10.0)
   - Database migration from JSON

10. **Developer Experience** ✅
    - TypeScript with strict types
    - Comprehensive testing (60% coverage)
    - Conventional commits
    - Automated CI/CD
    - Pre-commit hooks

---

## What's Been Done

### Recent Releases (Nov 2024 - Present)

**v1.10.7 (Latest)**
- Markdown code block copy button (#324)
- Vision model opt-out (#340)
- Chat history image handling improvements (#337)
- Android backdrop interaction fix (#335)
- Various bug fixes (#334)
- Automatic mmproj download (#332)
- Privacy configuration updates (#328)

**v1.10.x Series**
- Lookie Pal for vision tasks (#308)
- Android backup and restore (#307)
- Improved Chinese localization (#318)
- Reasoning parameter in thinking bubble (#294)
- Import/export chat sessions (#294)
- Redesigned thinking bubble (#294)
- Screen fragment restoration fix (Android #298)
- Missing/duplicated tokens fix (#301)

**v1.9.0**
- Hugging Face token authentication
- Access to gated models

**v1.8.x Series**
- Localization support (Japanese, Chinese)
- iPad support with landscape mode
- Pals feature launch

**Earlier Major Features**
- Hugging Face Hub integration (v1.5, Nov 2024)
- Benchmarking tool (v1.6.1)
- New app icon (Nov 2024, by Chun Te Lee)

### Development Infrastructure

**Testing:**
- 86 test files covering hooks, stores, components, screens
- Jest configuration with 60% coverage threshold
- Comprehensive mocking for React Native APIs
- CI runs tests on every PR

**CI/CD:**
- GitHub Actions workflows
- Automated testing on push/PR
- Automated releases with version bumping
- Platform-specific builds (iOS/Android)

**Code Quality:**
- ESLint with React Native config
- Prettier formatting
- TypeScript strict mode
- Husky pre-commit hooks
- Commitlint for conventional commits

---

## What's Working Well

### ✅ Core Functionality
- **On-device inference:** Stable LLM processing via llama.rn
- **Model downloads:** Reliable background downloads from Hugging Face
- **Chat interface:** Smooth, responsive, feature-rich
- **State management:** MobX stores working efficiently
- **Database:** WatermelonDB providing reliable persistence
- **Navigation:** Drawer navigation with gesture support

### ✅ User Experience
- **Performance metrics:** Real-time tokens/sec display
- **Message editing:** Edit and retry functionality
- **Markdown rendering:** Code blocks, formatting
- **Pals system:** Quick persona switching
- **Vision support:** Image input working
- **Localization:** Multi-language UI

### ✅ Platform Support
- **iOS:** App Store deployment, iPad support
- **Android:** Google Play deployment, backup/restore
- **Cross-platform:** Consistent UX across platforms

### ✅ Developer Experience
- **TypeScript:** Strong typing catches errors early
- **Testing:** Good coverage prevents regressions
- **CI/CD:** Automated releases reduce manual work
- **Documentation:** README, CONTRIBUTING, CODE_OF_CONDUCT
- **Community:** Active issue tracking and PR reviews

---

## What's Not Working / Known Issues

### 🔧 Minor Issues (from code TODOs)

1. **Network error handling in chat** (src/hooks/useChatSession.ts:424)
   - TODO comment suggests network error handling can be removed
   - Chat doesn't use network, so this is legacy code

2. **Arbitrary scroll offset** (src/hooks/useMoveScroll.ts:10)
   - `visibleAreaOffset = 300` is noted as "very arbitrary"
   - Works but could be calculated dynamically

3. **Model download edge case** (src/store/ModelStore.ts:659)
   - TODO about handling undefined models better
   - Rare edge case with unclear root cause

4. **Test mismatch** (src/hooks/__tests__/useChatSession.test.ts:66)
   - Test expects specific error message format
   - Marked as needing fix

5. **Copy text formatting** (README.md:108)
   - Preserving text formatting while copying is limited
   - Feature in progress

### 🐛 Recently Fixed (Recent Commits)
- ✅ Vision model backdrop blocking interaction (Android)
- ✅ Chat history image inclusion
- ✅ Automatic mmproj download
- ✅ Screen fragment restoration (Android)
- ✅ Missing/duplicated tokens during generation

### ⚠️ Potential Areas for Improvement

1. **Documentation:**
   - docs/getting_started.md is marked as "partially outdated"
   - No AI assistant guide (CLAUDE.md) exists yet

2. **Test Coverage:**
   - Target is 60%, room to increase
   - Some components may lack comprehensive tests

3. **Error Handling:**
   - Edge cases in model management could be more robust
   - Better error messages for users

4. **Performance:**
   - Scroll calculations could be more precise
   - Large model handling on low-memory devices

---

## What's Left to Do

### 🎯 Roadmap Items (from README.md)

1. **New Models**
   - Add support for more tiny LLMs
   - Expand model compatibility
   - Test newer quantization formats

2. **UI/UX Enhancements**
   - Continue improving interface
   - Better accessibility
   - Enhanced animations and transitions

3. **Improved Documentation**
   - Update outdated docs
   - Add CLAUDE.md for AI assistants ✨ (This document!)
   - More code examples
   - Architecture diagrams

4. **Performance Optimization**
   - Further optimize across device types
   - Better memory management
   - Faster model loading

5. **More Languages**
   - Additional localizations beyond Japanese and Chinese
   - Community translations

6. **Enhanced Error Handling**
   - Improve error recovery mechanisms
   - Better user-facing error messages
   - Graceful degradation

### 🔨 Technical Debt

1. **Clean up legacy code:**
   - Remove unused network error handling in chat
   - Fix test expectations to match current behavior
   - Calculate scroll offsets dynamically

2. **Improve type safety:**
   - Address any remaining `any` types
   - Stricter null checking

3. **Expand testing:**
   - Increase coverage beyond 60%
   - Add integration tests
   - Test more edge cases

4. **Refactoring opportunities:**
   - ModelStore.ts is quite large (2,134 lines)
   - Could benefit from splitting into smaller modules

---

## What to Do Next

### 🚀 Immediate Priorities

1. **Create CLAUDE.md** ✅ (In progress)
   - Comprehensive AI assistant guide
   - Codebase structure explanation
   - Development workflow documentation
   - Conventions and patterns

2. **Update outdated documentation**
   - Refresh docs/getting_started.md
   - Ensure all features are documented
   - Add screenshots for new features

3. **Address code TODOs**
   - Remove legacy network error handling
   - Fix dynamic scroll calculation
   - Improve model download edge case handling

### 🎨 Short-term Goals (1-2 months)

1. **Enhanced UI/UX:**
   - Improve text copying with formatting preservation
   - Better loading states
   - Enhanced error messages

2. **Performance:**
   - Optimize large model handling
   - Reduce app size
   - Faster startup time

3. **Testing:**
   - Increase coverage to 70%
   - Add missing component tests
   - Integration test suite

### 🌟 Medium-term Goals (3-6 months)

1. **Feature Enhancements:**
   - New model architectures support
   - Advanced chat features (search, folders)
   - Voice input/output
   - RAG (Retrieval-Augmented Generation)

2. **Platform Expansion:**
   - Desktop app (Electron or Tauri)
   - Web version (WASM)
   - More platform-specific optimizations

3. **Community:**
   - Plugin system for extensions
   - Model marketplace
   - User-contributed pals library

### 📊 Long-term Vision (6-12 months)

1. **Advanced AI Features:**
   - Multi-modal support (audio, video)
   - Model fine-tuning on-device
   - Federated learning experiments

2. **Enterprise Features:**
   - Team collaboration
   - Model version management
   - Analytics dashboard

3. **Ecosystem:**
   - Developer SDK
   - API for third-party integrations
   - Educational resources and tutorials

---

## Development Workflow Summary

### Getting Started
```bash
# Clone and setup
git clone https://github.com/a-ghorbani/pocketpal-ai
cd pocketpal-ai
yarn install
cd ios && pod install && cd ..

# Run
yarn ios         # iOS simulator
yarn android     # Android emulator
```

### Development Commands
```bash
yarn start              # Start Metro bundler
yarn start:reset        # Reset cache and start
yarn lint               # Run ESLint
yarn lint:fix           # Auto-fix linting issues
yarn format             # Format with Prettier
yarn typecheck          # TypeScript type checking
yarn test               # Run Jest tests
yarn clean              # Clean build artifacts
```

### Contributing Workflow
1. Fork repository
2. Create feature branch: `git checkout -b feature/your-feature`
3. Make changes and test on both platforms
4. Run linting and type checking
5. Write tests for new features
6. Commit with conventional format: `feat: add feature`
7. Push and open PR

### Commit Convention
- `feat:` New features
- `fix:` Bug fixes
- `docs:` Documentation changes
- `chore:` Maintenance tasks (refactoring, deps, config)

---

## Key Metrics

- **Version:** 1.10.7
- **License:** MIT
- **Languages:** TypeScript (primary), Java (Android), Objective-C/Swift (iOS)
- **Lines of Code:** ~50,000+ (estimated)
- **Store Code:** 4,013 lines across 8 stores
- **Components:** 56 reusable components
- **Test Files:** 86
- **Test Coverage:** 60% threshold
- **Dependencies:** 50+ production, 30+ dev
- **Screens:** 9 (7 main + 1 debug + migration)
- **Supported Platforms:** iOS 13+, Android 6.0+
- **App Store:** Available on both iOS App Store and Google Play
- **Contributors:** Active open-source community
- **Release Frequency:** Regular (multiple releases per month)

---

## Conclusion

PocketPal AI is a **well-architected, actively maintained, production-grade mobile application** that successfully delivers on its promise of privacy-focused, on-device AI. The project demonstrates professional development practices, strong technical foundations, and a clear vision for the future.

**Strengths:**
- Solid technical architecture (React Native + MobX + WatermelonDB + llama.rn)
- Active development with regular releases
- Good test coverage and CI/CD
- Clear documentation and contribution guidelines
- Strong privacy focus
- Cross-platform support

**Areas for Growth:**
- Increase test coverage beyond 60%
- Update outdated documentation
- Clean up minor technical debt
- Expand feature set per roadmap

**Next Steps:**
1. ✅ Complete CLAUDE.md guide for AI assistants
2. Update getting_started.md documentation
3. Address code TODOs
4. Continue feature development per roadmap
5. Expand testing coverage
6. Engage community for translations and contributions

The project is in an **excellent state** for continued growth and community contributions. The codebase is ready for AI assistants to contribute effectively with proper guidance (hence the creation of CLAUDE.md).

---

**Document Prepared By:** Claude (Anthropic AI Assistant)
**For:** PocketPal AI Development Team
**Purpose:** Repository status assessment and AI assistant onboarding

*This document will be kept up to date as the project evolves.*
