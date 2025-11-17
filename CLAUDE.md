# CLAUDE.md - AI Assistant Guide for PocketPal AI

**Version:** 1.0.0
**Last Updated:** November 17, 2025
**For:** Claude and other AI assistants contributing to PocketPal AI

---

## Introduction

This document provides comprehensive guidance for AI assistants (like Claude) working on the PocketPal AI codebase. It explains the architecture, conventions, workflows, and best practices to help AI assistants make effective contributions.

**What is PocketPal AI?**
A privacy-focused mobile app (iOS/Android) that runs Small Language Models entirely on-device using React Native and llama.cpp. No internet required, no data leaves the phone.

---

## Table of Contents

1. [Quick Reference](#quick-reference)
2. [Codebase Architecture](#codebase-architecture)
3. [Key Technologies](#key-technologies)
4. [Directory Structure](#directory-structure)
5. [Development Workflow](#development-workflow)
6. [Code Conventions](#code-conventions)
7. [State Management Patterns](#state-management-patterns)
8. [Database Layer](#database-layer)
9. [Testing Strategy](#testing-strategy)
10. [Common Tasks](#common-tasks)
11. [Debugging Guide](#debugging-guide)
12. [Important Files Reference](#important-files-reference)
13. [Do's and Don'ts](#dos-and-donts)

---

## Quick Reference

### Essential Commands
```bash
# Development
yarn start              # Start Metro bundler
yarn ios               # Run on iOS simulator
yarn android           # Run on Android emulator

# Code Quality
yarn lint              # Check for linting errors
yarn typecheck         # TypeScript type checking
yarn test              # Run tests
yarn format            # Format code with Prettier

# Cleaning
yarn clean             # Clean all build artifacts
yarn start:reset       # Reset Metro cache
```

### File Locations (Most Commonly Modified)
- **Stores:** `src/store/` (MobX state management)
- **Screens:** `src/screens/` (Main app screens)
- **Components:** `src/components/` (Reusable UI components)
- **Hooks:** `src/hooks/` (Custom React hooks)
- **Database Models:** `src/database/models/` (WatermelonDB models)
- **Types:** `src/utils/types.ts` (TypeScript type definitions)
- **Localization:** `src/utils/l10n/` (Translations)

### Key Stores (Most Frequently Updated)
1. `ModelStore.ts` - Model loading, inference, downloads (2,134 lines)
2. `ChatSessionStore.ts` - Chat sessions and messages (728 lines)
3. `HFStore.ts` - Hugging Face integration (325 lines)
4. `UIStore.ts` - UI preferences and theme (146 lines)
5. `PalStore.ts` - Personalized AI assistants (104 lines)

---

## Codebase Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────┐
│                  React Native App                    │
│                     (App.tsx)                        │
└─────────────────────────────────────────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
    ┌───▼────┐     ┌────▼─────┐    ┌────▼─────┐
    │ Screens│     │Components│    │  Hooks   │
    └───┬────┘     └────┬─────┘    └────┬─────┘
        │               │                │
        └───────────────┼────────────────┘
                        │
                   ┌────▼─────┐
                   │  Stores  │ (MobX)
                   │ (State)  │
                   └────┬─────┘
                        │
           ┌────────────┼────────────┐
           │            │            │
      ┌────▼─────┐ ┌───▼────┐ ┌────▼─────┐
      │WatermelonDB │ API   │ │ llama.rn │
      │ (SQLite) │ │(HF)   │ │  (LLM)   │
      └──────────┘ └────────┘ └──────────┘
```

### Architecture Patterns

**1. MobX State Management**
- Observable stores for reactive state
- Actions modify state
- Computed values derive from state
- Observers (components) react to changes

**2. Repository Pattern**
- Repositories abstract database access
- Example: `ChatSessionRepository` manages chat CRUD operations
- Stores use repositories, not direct DB access

**3. Component Composition**
- Small, focused components
- Reusable across screens
- Props-driven with minimal internal state

**4. Custom Hooks**
- Business logic extracted to hooks
- Example: `useChatSession` handles chat operations
- Makes components cleaner, logic testable

---

## Key Technologies

### Core Stack

**React Native 0.76.3**
- Cross-platform mobile framework
- Uses Fabric (new architecture)
- Hermes JavaScript engine

**TypeScript 5.0.4**
- Strict mode enabled
- Decorators for MobX
- Type-safe development

**MobX 6.12.3**
```typescript
// Observable state
class MyStore {
  @observable value = 0;

  @action
  increment() {
    this.value++;
  }

  @computed
  get doubled() {
    return this.value * 2;
  }
}

// React component
const MyComponent = observer(() => {
  const { value } = myStore;
  return <Text>{value}</Text>;
});
```

**WatermelonDB 0.28.0**
```typescript
// Define model
class Message extends Model {
  static table = 'messages';
  @field('content') content!: string;
  @field('role') role!: string;
}

// Query
const messages = await database
  .get<Message>('messages')
  .query(Q.where('role', 'user'))
  .fetch();
```

**@pocketpalai/llama.rn**
```typescript
// Initialize model
const context = await initLlama({
  model: modelPath,
  n_ctx: 2048,
  n_gpu_layers: 33,
});

// Generate completion
const result = await context.completion({
  prompt: 'Hello',
  n_predict: 100,
});
```

### UI Libraries

**React Native Paper**
- Material Design components
- Theming support
- Components: Button, TextInput, Card, etc.

**React Navigation**
- DrawerNavigator for main navigation
- StackNavigator for nested navigation
- Type-safe navigation with TypeScript

**@gorhom/bottom-sheet**
- Bottom sheet modals
- Gesture-based interactions
- Custom backdrops

---

## Directory Structure

```
src/
├── api/                          # External API calls
│   ├── benchmark.ts              # Benchmark submission
│   ├── feedback.ts               # User feedback submission
│   └── huggingface.ts            # HF Hub API
│
├── assets/
│   ├── fonts/                    # Custom fonts
│   └── icons/                    # App icons
│
├── components/                   # Reusable UI components
│   ├── ChatView/                 # Main chat interface
│   │   ├── ChatView.tsx
│   │   ├── styles.ts
│   │   └── __tests__/
│   ├── Bubble/                   # Message bubbles
│   ├── CompletionSettings/       # LLM settings UI
│   ├── DatabaseMigration/        # Migration UI
│   └── [50+ more components]/
│
├── config/
│   └── urls.ts                   # API endpoints
│
├── database/
│   ├── index.ts                  # DB initialization
│   ├── schema.ts                 # DB schema definition
│   └── models/                   # WatermelonDB models
│       ├── ChatSession.ts
│       ├── Message.ts
│       ├── CompletionSetting.ts
│       └── GlobalSetting.ts
│
├── hooks/                        # Custom React hooks
│   ├── useChatSession.ts         # Chat operations (422 lines)
│   ├── useMemoryCheck.ts         # Memory validation
│   ├── useMoveScroll.ts          # Auto-scroll
│   ├── useTheme.ts               # Theme access
│   └── __tests__/
│
├── repositories/                 # Data access layer
│   ├── ChatSessionRepository.ts  # Chat CRUD operations
│   └── __tests__/
│
├── screens/                      # App screens
│   ├── ChatScreen/               # Chat interface
│   ├── ModelsScreen/             # Model management
│   │   ├── ModelsScreen.tsx
│   │   ├── HFModelSearch/        # HF integration
│   │   └── __tests__/
│   ├── PalsScreen/               # Pals management
│   ├── BenchmarkScreen/          # Performance testing
│   ├── SettingsScreen/           # App settings
│   ├── AboutScreen/              # Info & feedback
│   └── DevToolsScreen/           # Debug tools
│
├── services/                     # Business logic
│   └── downloads/                # Download management
│       ├── DownloadManager.ts
│       └── types.ts
│
├── store/                        # MobX stores
│   ├── ModelStore.ts             # Model management (2,134 lines)
│   ├── ChatSessionStore.ts       # Chat state (728 lines)
│   ├── HFStore.ts                # HF integration (325 lines)
│   ├── UIStore.ts                # UI state (146 lines)
│   ├── PalStore.ts               # Pals state (104 lines)
│   ├── BenchmarkStore.ts         # Benchmark state (56 lines)
│   ├── FeedbackStore.ts          # Feedback state (57 lines)
│   ├── defaultModels.ts          # Default model configs
│   ├── index.ts                  # Store exports
│   └── __tests__/
│
└── utils/                        # Utilities
    ├── types.ts                  # TypeScript types
    ├── index.ts                  # Utility functions
    ├── chat.ts                   # Chat helpers
    ├── fb.ts                     # Firebase setup
    ├── modelSettings.ts          # Model configurations
    ├── navigationConstants.ts    # Route names
    ├── l10n/                     # Localization
    │   ├── en.ts
    │   ├── ja.ts
    │   └── zh.ts
    └── __tests__/
```

### File Naming Conventions

- **Components:** PascalCase (e.g., `ChatView.tsx`)
- **Hooks:** camelCase with `use` prefix (e.g., `useChatSession.ts`)
- **Stores:** PascalCase with `Store` suffix (e.g., `ModelStore.ts`)
- **Utils:** camelCase (e.g., `modelSettings.ts`)
- **Tests:** `[filename].test.ts(x)` or in `__tests__/` directory
- **Styles:** `styles.ts` co-located with component

---

## Development Workflow

### 1. Setting Up Development Environment

```bash
# Clone repository
git clone https://github.com/a-ghorbani/pocketpal-ai
cd pocketpal-ai

# Install dependencies
yarn install

# iOS setup
cd ios
pod install
cd ..

# Create .env file from example
cp .env.example .env
# Fill in required values

# Run app
yarn ios        # iOS
yarn android    # Android
```

### 2. Making Changes

**Step-by-step workflow:**

1. **Create feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make changes**
   - Edit relevant files
   - Follow code conventions (see below)
   - Add TypeScript types

3. **Test changes**
   ```bash
   # Run on simulator/emulator
   yarn ios
   yarn android

   # Run tests
   yarn test

   # Type check
   yarn typecheck

   # Lint
   yarn lint
   ```

4. **Write tests**
   - Add tests for new functionality
   - Update existing tests if behavior changed
   - Ensure coverage stays above 60%

5. **Commit changes**
   ```bash
   # Stage files
   git add .

   # Commit with conventional format
   git commit -m "feat: add new feature"
   # or
   git commit -m "fix: resolve bug"
   ```

6. **Push and create PR**
   ```bash
   git push origin feature/your-feature-name
   ```

### 3. Commit Message Convention

**Format:** `<type>: <description>`

**Types:**
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `chore:` Maintenance (refactoring, deps, config)
- `test:` Adding/updating tests
- `style:` Code style changes (formatting)
- `perf:` Performance improvements

**Examples:**
```bash
feat: add markdown code block copy button
fix: resolve chat history image inclusion
docs: update README with new features
chore: bump version to 1.10.7
test: add tests for useChatSession hook
```

**Important:** Husky runs commitlint to enforce this convention.

---

## Code Conventions

### TypeScript

**1. Use Strict Typing**
```typescript
// ✅ Good
interface Message {
  id: string;
  content: string;
  role: 'user' | 'assistant' | 'system';
}

const sendMessage = (message: Message): Promise<void> => {
  // ...
};

// ❌ Bad
const sendMessage = (message: any): any => {
  // ...
};
```

**2. Define Types in `utils/types.ts`**
```typescript
// src/utils/types.ts
export namespace MessageType {
  export interface Base {
    id: string;
    content: string;
    createdAt: Date;
  }

  export interface User extends Base {
    role: 'user';
  }

  export interface Assistant extends Base {
    role: 'assistant';
    tokensPerSecond?: number;
  }
}
```

**3. Use Type Guards**
```typescript
const isUserMessage = (msg: Message): msg is UserMessage => {
  return msg.role === 'user';
};
```

### React Native Components

**1. Use Functional Components with Hooks**
```typescript
// ✅ Good
import React from 'react';
import { observer } from 'mobx-react';

interface Props {
  title: string;
  onPress: () => void;
}

export const MyComponent = observer(({ title, onPress }: Props) => {
  return (
    <Button onPress={onPress}>
      {title}
    </Button>
  );
});

// ❌ Bad - Class components
class MyComponent extends React.Component {
  // ...
}
```

**2. Co-locate Styles**
```typescript
// MyComponent/MyComponent.tsx
import { StyleSheet } from 'react-native';
import { styles } from './styles';

// MyComponent/styles.ts
import { StyleSheet } from 'react-native';
import { Theme } from '../../utils/types';

export const createStyles = (theme: Theme) => StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: theme.colors.background,
  },
});
```

**3. Use Theme**
```typescript
import { useTheme } from '../../hooks';

const MyComponent = () => {
  const theme = useTheme();
  const styles = createStyles(theme);

  return <View style={styles.container} />;
};
```

### MobX Patterns

**1. Store Structure**
```typescript
import { makeObservable, observable, action, computed } from 'mobx';

class MyStore {
  @observable
  items: Item[] = [];

  @observable
  isLoading = false;

  constructor() {
    makeObservable(this);
  }

  @action
  addItem(item: Item) {
    this.items.push(item);
  }

  @action
  async fetchItems() {
    this.isLoading = true;
    try {
      const items = await api.getItems();
      this.items = items;
    } finally {
      this.isLoading = false;
    }
  }

  @computed
  get itemCount() {
    return this.items.length;
  }
}

export const myStore = new MyStore();
```

**2. Using Stores in Components**
```typescript
import { observer } from 'mobx-react';
import { myStore } from '../store';

const MyComponent = observer(() => {
  const { items, isLoading, addItem } = myStore;

  if (isLoading) {
    return <Loading />;
  }

  return (
    <FlatList
      data={items}
      renderItem={({ item }) => <ItemView item={item} />}
    />
  );
});
```

### Database Operations

**1. Define Models**
```typescript
import { Model } from '@nozbe/watermelondb';
import { field, date } from '@nozbe/watermelondb/decorators';

export class Message extends Model {
  static table = 'messages';

  @field('content') content!: string;
  @field('role') role!: string;
  @date('created_at') createdAt!: Date;
}
```

**2. Use Repositories**
```typescript
// repositories/ChatSessionRepository.ts
export class ChatSessionRepository {
  constructor(private database: Database) {}

  async createSession(name: string): Promise<ChatSession> {
    return this.database.write(async () => {
      return this.database.get<ChatSession>('chat_sessions').create(session => {
        session.name = name;
        session.createdAt = new Date();
      });
    });
  }

  async getSession(id: string): Promise<ChatSession | null> {
    try {
      return await this.database.get<ChatSession>('chat_sessions').find(id);
    } catch {
      return null;
    }
  }
}
```

**3. Queries**
```typescript
import { Q } from '@nozbe/watermelondb';

// Simple query
const messages = await database
  .get<Message>('messages')
  .query(Q.where('session_id', sessionId))
  .fetch();

// Complex query
const recentUserMessages = await database
  .get<Message>('messages')
  .query(
    Q.where('role', 'user'),
    Q.where('created_at', Q.gt(Date.now() - 86400000)),
    Q.sortBy('created_at', Q.desc),
    Q.take(10)
  )
  .fetch();
```

---

## State Management Patterns

### Store Responsibilities

**ModelStore** (`src/store/ModelStore.ts`)
- Model loading/unloading
- LLM inference
- GPU layer configuration
- Model downloads
- File system operations

**ChatSessionStore** (`src/store/ChatSessionStore.ts`)
- Chat session management
- Message CRUD
- Active session tracking
- Session switching

**UIStore** (`src/store/UIStore.ts`)
- Theme (light/dark)
- Language selection
- UI preferences
- Drawer state

**HFStore** (`src/store/HFStore.ts`)
- Hugging Face model search
- Model bookmarks
- Authentication token
- Model metadata

**PalStore** (`src/store/PalStore.ts`)
- Pal creation/editing
- Pal selection
- Default pals (Lookie)

### State Flow Example: Sending a Message

```typescript
// 1. User types message and presses send (ChatScreen)
const handleSend = async (text: string) => {
  // 2. useChatSession hook handles logic
  await sendMessage(text);
};

// 3. Hook calls store action
const sendMessage = async (text: string) => {
  // 4. Add user message to DB via ChatSessionStore
  await chatSessionStore.addMessageToCurrentSession({
    content: text,
    role: 'user',
  });

  // 5. Get LLM completion from ModelStore
  const response = await modelStore.generateCompletion(text);

  // 6. Add assistant message to DB
  await chatSessionStore.addMessageToCurrentSession({
    content: response,
    role: 'assistant',
  });
};

// 7. Observer components re-render automatically
// ChatView observes chatSessionStore.messages and updates UI
```

---

## Database Layer

### Schema

**Tables:**
1. `chat_sessions` - Chat sessions
2. `messages` - Individual messages
3. `completion_settings` - LLM parameters per session
4. `global_settings` - App-wide settings

### Models

**ChatSession** (`src/database/models/ChatSession.ts`)
```typescript
export class ChatSession extends Model {
  static table = 'chat_sessions';
  static associations = {
    messages: { type: 'has_many', foreignKey: 'session_id' },
  };

  @field('name') name!: string;
  @field('pal_id') palId!: string | null;
  @date('created_at') createdAt!: Date;
  @date('updated_at') updatedAt!: Date;
}
```

**Message** (`src/database/models/Message.ts`)
```typescript
export class Message extends Model {
  static table = 'messages';
  static associations = {
    session: { type: 'belongs_to', key: 'session_id' },
  };

  @field('session_id') sessionId!: string;
  @field('content') content!: string;
  @field('role') role!: string;
  @field('image_path') imagePath!: string | null;
  @date('created_at') createdAt!: Date;
}
```

### Migrations

Schema changes require migrations:

```typescript
// src/database/schema.ts
export const schema = appSchema({
  version: 2, // Increment version
  tables: [
    tableSchema({
      name: 'messages',
      columns: [
        { name: 'content', type: 'string' },
        { name: 'role', type: 'string' },
        { name: 'image_path', type: 'string', isOptional: true }, // New column
        { name: 'created_at', type: 'number' },
      ],
    }),
  ],
});

// Add migration
export const migrations = schemaMigrations({
  migrations: [
    {
      toVersion: 2,
      steps: [
        addColumns({
          table: 'messages',
          columns: [
            { name: 'image_path', type: 'string', isOptional: true },
          ],
        }),
      ],
    },
  ],
});
```

---

## Testing Strategy

### Test Structure

**Unit Tests:** Individual functions, utilities
**Component Tests:** React component rendering
**Hook Tests:** Custom hook behavior
**Store Tests:** MobX store actions and computed values
**Integration Tests:** Multi-component interactions

### Writing Tests

**1. Component Tests**
```typescript
// src/components/Bubble/__tests__/Bubble.test.tsx
import React from 'react';
import { render } from '@testing-library/react-native';
import { Bubble } from '../Bubble';

describe('Bubble', () => {
  it('renders user message', () => {
    const { getByText } = render(
      <Bubble
        message={{ content: 'Hello', role: 'user' }}
      />
    );
    expect(getByText('Hello')).toBeTruthy();
  });

  it('applies correct styles for assistant message', () => {
    const { getByTestId } = render(
      <Bubble
        message={{ content: 'Hi', role: 'assistant' }}
      />
    );
    const bubble = getByTestId('bubble');
    expect(bubble.props.style).toMatchObject({
      backgroundColor: expect.any(String),
    });
  });
});
```

**2. Hook Tests**
```typescript
// src/hooks/__tests__/useChatSession.test.ts
import { renderHook, act } from '@testing-library/react-hooks';
import { useChatSession } from '../useChatSession';

describe('useChatSession', () => {
  it('sends message successfully', async () => {
    const { result } = renderHook(() => useChatSession());

    await act(async () => {
      await result.current.sendMessage('Hello');
    });

    expect(result.current.messages).toHaveLength(2); // user + assistant
  });
});
```

**3. Store Tests**
```typescript
// src/store/__tests__/ChatSessionStore.test.ts
import { ChatSessionStore } from '../ChatSessionStore';

describe('ChatSessionStore', () => {
  let store: ChatSessionStore;

  beforeEach(() => {
    store = new ChatSessionStore();
  });

  it('creates new session', async () => {
    await store.createSession('Test Session');
    expect(store.sessions).toHaveLength(1);
    expect(store.sessions[0].name).toBe('Test Session');
  });

  it('switches active session', () => {
    const session1 = store.sessions[0];
    const session2 = store.sessions[1];

    store.setActiveSession(session2.id);
    expect(store.activeSessionId).toBe(session2.id);
  });
});
```

### Running Tests

```bash
# Run all tests
yarn test

# Run specific test file
yarn test Bubble.test.tsx

# Run with coverage
yarn test --coverage

# Watch mode
yarn test --watch
```

### Coverage Requirements

- **Minimum:** 60% across branches, functions, lines, statements
- **Goal:** Increase to 70-80%
- **Excluded:** `DevToolsScreen`, index files, type files, styles

---

## Common Tasks

### Task 1: Adding a New Screen

1. **Create screen directory**
   ```bash
   mkdir src/screens/NewScreen
   touch src/screens/NewScreen/NewScreen.tsx
   touch src/screens/NewScreen/styles.ts
   touch src/screens/NewScreen/index.ts
   ```

2. **Implement screen component**
   ```typescript
   // NewScreen.tsx
   import React from 'react';
   import { View, Text } from 'react-native';
   import { observer } from 'mobx-react';
   import { useTheme } from '../../hooks';
   import { createStyles } from './styles';

   export const NewScreen = observer(() => {
     const theme = useTheme();
     const styles = createStyles(theme);

     return (
       <View style={styles.container}>
         <Text>New Screen</Text>
       </View>
     );
   });
   ```

3. **Add styles**
   ```typescript
   // styles.ts
   import { StyleSheet } from 'react-native';
   import { Theme } from '../../utils/types';

   export const createStyles = (theme: Theme) => StyleSheet.create({
     container: {
       flex: 1,
       backgroundColor: theme.colors.background,
     },
   });
   ```

4. **Export**
   ```typescript
   // index.ts
   export { NewScreen } from './NewScreen';
   ```

5. **Add to navigation**
   ```typescript
   // App.tsx
   import { NewScreen } from './src/screens';

   <Drawer.Screen
     name="NewScreen"
     component={gestureHandlerRootHOC(NewScreen)}
     options={{
       title: 'New Screen',
     }}
   />
   ```

6. **Add route constant**
   ```typescript
   // src/utils/navigationConstants.ts
   export const ROUTES = {
     // ...
     NEW_SCREEN: 'NewScreen',
   };
   ```

7. **Add localization**
   ```typescript
   // src/utils/l10n/en.ts
   export const en = {
     screenTitles: {
       // ...
       newScreen: 'New Screen',
     },
   };
   ```

### Task 2: Adding a New MobX Store

1. **Create store file**
   ```typescript
   // src/store/NewStore.ts
   import { makeObservable, observable, action, computed } from 'mobx';
   import { makePersistable } from 'mobx-persist-store';
   import AsyncStorage from '@react-native-async-storage/async-storage';

   class NewStore {
     @observable
     data: string[] = [];

     @observable
     isLoading = false;

     constructor() {
       makeObservable(this);

       // Persist state
       makePersistable(this, {
         name: 'NewStore',
         properties: ['data'],
         storage: AsyncStorage,
       });
     }

     @action
     addData(item: string) {
       this.data.push(item);
     }

     @action
     async fetchData() {
       this.isLoading = true;
       try {
         // Fetch data
       } finally {
         this.isLoading = false;
       }
     }

     @computed
     get dataCount() {
       return this.data.length;
     }
   }

   export const newStore = new NewStore();
   ```

2. **Export from index**
   ```typescript
   // src/store/index.ts
   export { newStore } from './NewStore';
   ```

3. **Use in component**
   ```typescript
   import { observer } from 'mobx-react';
   import { newStore } from '../store';

   const MyComponent = observer(() => {
     const { data, addData } = newStore;
     return <View>...</View>;
   });
   ```

### Task 3: Adding Database Model and Table

1. **Define model**
   ```typescript
   // src/database/models/NewModel.ts
   import { Model } from '@nozbe/watermelondb';
   import { field, date } from '@nozbe/watermelondb/decorators';

   export class NewModel extends Model {
     static table = 'new_table';

     @field('name') name!: string;
     @field('description') description!: string;
     @date('created_at') createdAt!: Date;
   }
   ```

2. **Update schema**
   ```typescript
   // src/database/schema.ts
   export const schema = appSchema({
     version: 3, // Increment
     tables: [
       // ... existing tables
       tableSchema({
         name: 'new_table',
         columns: [
           { name: 'name', type: 'string' },
           { name: 'description', type: 'string' },
           { name: 'created_at', type: 'number' },
         ],
       }),
     ],
   });
   ```

3. **Add migration**
   ```typescript
   // src/database/schema.ts
   export const migrations = schemaMigrations({
     migrations: [
       // ... existing migrations
       {
         toVersion: 3,
         steps: [
           createTable({
             name: 'new_table',
             columns: [
               { name: 'name', type: 'string' },
               { name: 'description', type: 'string' },
               { name: 'created_at', type: 'number' },
             ],
           }),
         ],
       },
     ],
   });
   ```

4. **Export model**
   ```typescript
   // src/database/models/index.ts
   export { NewModel } from './NewModel';
   ```

5. **Register model**
   ```typescript
   // src/database/index.ts
   import { NewModel } from './models';

   const adapter = new SQLiteAdapter({
     schema,
     migrations,
   });

   export const database = new Database({
     adapter,
     modelClasses: [
       ChatSession,
       Message,
       NewModel, // Add here
     ],
   });
   ```

### Task 4: Adding Localization

1. **Add to English**
   ```typescript
   // src/utils/l10n/en.ts
   export const en = {
     common: {
       // ...
       newFeature: 'New Feature',
       newFeatureDescription: 'This is a new feature',
     },
   };
   ```

2. **Add to other languages**
   ```typescript
   // src/utils/l10n/ja.ts
   export const ja = {
     common: {
       // ...
       newFeature: '新機能',
       newFeatureDescription: 'これは新しい機能です',
     },
   };

   // src/utils/l10n/zh.ts
   export const zh = {
     common: {
       // ...
       newFeature: '新功能',
       newFeatureDescription: '这是一个新功能',
     },
   };
   ```

3. **Use in component**
   ```typescript
   import { useContext } from 'react';
   import { L10nContext } from '../utils';

   const MyComponent = () => {
     const l10n = useContext(L10nContext);
     return <Text>{l10n.common.newFeature}</Text>;
   };
   ```

### Task 5: Adding a New Component

1. **Create component directory**
   ```bash
   mkdir src/components/NewComponent
   touch src/components/NewComponent/NewComponent.tsx
   touch src/components/NewComponent/styles.ts
   touch src/components/NewComponent/index.ts
   ```

2. **Implement component**
   ```typescript
   // NewComponent.tsx
   import React from 'react';
   import { View, Text } from 'react-native';
   import { useTheme } from '../../hooks';
   import { createStyles } from './styles';

   interface Props {
     title: string;
     onPress?: () => void;
   }

   export const NewComponent = ({ title, onPress }: Props) => {
     const theme = useTheme();
     const styles = createStyles(theme);

     return (
       <View style={styles.container}>
         <Text style={styles.title}>{title}</Text>
       </View>
     );
   };
   ```

3. **Add styles**
   ```typescript
   // styles.ts
   import { StyleSheet } from 'react-native';
   import { Theme } from '../../utils/types';

   export const createStyles = (theme: Theme) => StyleSheet.create({
     container: {
       padding: 16,
     },
     title: {
       fontSize: 18,
       color: theme.colors.onBackground,
     },
   });
   ```

4. **Export**
   ```typescript
   // index.ts
   export { NewComponent } from './NewComponent';
   ```

5. **Export from components index**
   ```typescript
   // src/components/index.ts
   export { NewComponent } from './NewComponent';
   ```

6. **Write tests**
   ```typescript
   // __tests__/NewComponent.test.tsx
   import React from 'react';
   import { render } from '@testing-library/react-native';
   import { NewComponent } from '../NewComponent';

   describe('NewComponent', () => {
     it('renders title', () => {
       const { getByText } = render(<NewComponent title="Test" />);
       expect(getByText('Test')).toBeTruthy();
     });
   });
   ```

---

## Debugging Guide

### Common Issues and Solutions

**Issue 1: Metro bundler cache issues**
```bash
# Solution
yarn start:reset
# or
rm -rf node_modules
yarn install
yarn start:reset
```

**Issue 2: iOS build failures**
```bash
# Clean build
yarn clean:ios
cd ios
pod deintegrate
pod install
cd ..
yarn ios
```

**Issue 3: Android build failures**
```bash
# Clean Gradle
yarn clean:android
cd android
./gradlew clean
cd ..
yarn android
```

**Issue 4: TypeScript errors**
```bash
# Check for type errors
yarn typecheck

# Common fixes:
# - Add missing types
# - Update @types/* packages
# - Check tsconfig.json
```

**Issue 5: MobX not updating UI**
- Ensure component is wrapped with `observer()`
- Check that store properties are `@observable`
- Verify actions are marked with `@action`

**Issue 6: Database errors**
- Check schema version matches migrations
- Verify model is registered in database initialization
- Clear app data and reinstall (destructive)

### Debugging Tools

**1. React Native Debugger**
- Install: https://github.com/jhen0409/react-native-debugger
- Enable: Shake device → "Debug"

**2. Flipper**
- Comes with React Native
- Network requests, logs, layout inspector

**3. DevToolsScreen**
- Available in `__DEV__` mode
- View store state
- Test database queries
- Clear data

**4. Console Logging**
```typescript
// Basic log
console.log('Message:', data);

// MobX reactions
import { reaction } from 'mobx';

reaction(
  () => modelStore.isLoading,
  isLoading => console.log('Loading:', isLoading)
);
```

---

## Important Files Reference

### Configuration Files

**package.json** - Dependencies, scripts, metadata
**tsconfig.json** - TypeScript configuration
**babel.config.js** - Babel transpilation
**metro.config.js** - Metro bundler config
**.eslintrc.js** - ESLint rules
**jest.config.js** - Jest test config
**.env** - Environment variables (not in git)
**.env.example** - Environment template

### Entry Points

**index.js** - App registration
**App.tsx** - Main app component
**src/store/index.ts** - Store exports
**src/database/index.ts** - Database initialization
**src/components/index.ts** - Component exports

### Key Business Logic

**src/hooks/useChatSession.ts** - Chat operations (422 lines)
**src/store/ModelStore.ts** - Model management (2,134 lines)
**src/store/ChatSessionStore.ts** - Chat state (728 lines)
**src/repositories/ChatSessionRepository.ts** - Chat DB operations

### Platform-Specific

**ios/Podfile** - iOS dependencies
**ios/PocketPal/Info.plist** - iOS app configuration
**android/build.gradle** - Android build config
**android/app/build.gradle** - Android app config
**android/app/src/main/AndroidManifest.xml** - Android manifest

---

## Do's and Don'ts

### ✅ Do's

**Code Quality:**
- ✅ Write TypeScript with proper types
- ✅ Use MobX `@observable`, `@action`, `@computed` decorators
- ✅ Wrap components with `observer()` when using MobX
- ✅ Follow conventional commit format
- ✅ Write tests for new features
- ✅ Run `yarn lint` and `yarn typecheck` before committing
- ✅ Co-locate styles with components
- ✅ Use theme for colors and spacing
- ✅ Extract business logic to hooks or stores
- ✅ Use localization for all user-facing text

**Architecture:**
- ✅ Use repositories for database access
- ✅ Keep components small and focused
- ✅ Use custom hooks for reusable logic
- ✅ Follow the existing directory structure
- ✅ Use WatermelonDB for persistence
- ✅ Handle errors gracefully
- ✅ Clean up resources (listeners, timers)

**Development:**
- ✅ Test on both iOS and Android
- ✅ Test on different screen sizes
- ✅ Consider accessibility
- ✅ Optimize for performance
- ✅ Document complex logic
- ✅ Update README if adding user-facing features

### ❌ Don'ts

**Code Quality:**
- ❌ Use `any` type
- ❌ Skip type definitions
- ❌ Ignore ESLint errors
- ❌ Commit failing tests
- ❌ Use inline styles in JSX
- ❌ Hardcode strings (use l10n)
- ❌ Leave console.logs in production code
- ❌ Modify state outside actions
- ❌ Forget `observer()` wrapper

**Architecture:**
- ❌ Access database directly from components
- ❌ Put business logic in components
- ❌ Create God components (>500 lines)
- ❌ Skip error handling
- ❌ Mutate props
- ❌ Use class components (use functional)
- ❌ Create circular dependencies

**Development:**
- ❌ Push to main without PR
- ❌ Skip testing on one platform
- ❌ Decrease test coverage
- ❌ Break existing functionality
- ❌ Ignore TypeScript errors
- ❌ Use deprecated APIs
- ❌ Add unnecessary dependencies

---

## Additional Resources

### External Documentation

- **React Native:** https://reactnative.dev/
- **MobX:** https://mobx.js.org/
- **WatermelonDB:** https://nozbe.github.io/WatermelonDB/
- **React Navigation:** https://reactnavigation.org/
- **llama.cpp:** https://github.com/ggerganov/llama.cpp
- **llama.rn:** https://github.com/mybigday/llama.rn

### Internal Documentation

- **README.md** - Project overview, installation, usage
- **CONTRIBUTING.md** - Contribution guidelines
- **CODE_OF_CONDUCT.md** - Community standards
- **UPDATES.md** - Repository status and recent work

### Community

- **GitHub Issues:** https://github.com/a-ghorbani/pocketpal-ai/issues
- **GitHub Discussions:** https://github.com/a-ghorbani/pocketpal-ai/discussions

---

## Changelog

**v1.0.0 (Nov 17, 2025)**
- Initial CLAUDE.md creation
- Comprehensive codebase documentation
- Architecture, conventions, workflows
- Common tasks and debugging guide

---

## Feedback and Updates

This document is maintained alongside the codebase. If you find outdated information, missing details, or have suggestions for improvement:

1. Open an issue on GitHub
2. Submit a PR with updates
3. Discuss in GitHub Discussions

**Last Reviewed:** November 17, 2025
**Next Review:** When major architectural changes occur

---

**Happy Contributing! 🚀**

This guide aims to help AI assistants understand PocketPal AI deeply and contribute effectively. When in doubt, refer to existing code patterns and ask questions in GitHub issues.
