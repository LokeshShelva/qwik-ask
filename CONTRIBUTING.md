# Contributing to QwikAsk

So, you want to help make QwikAsk even faster/lazier? You're my kind of person. 🤝

## Prerequisites

Before you start hacking, make sure you have the following installed:

- **Node.js** (v18 or later)
- **Rust** (latest stable)
- **Yarn** (because we like it)
- [Tauri Prerequisites](https://tauri.app/v1/guides/getting-started/prerequisites) (C++ build tools, WebView2, etc.)

## Getting Started

1.  **Clone the repo**
    ```bash
    git clone https://github.com/LokeshShelva/qwik-ask.git
    cd qwik-ask
    ```

2.  **Install dependencies**
    ```bash
    yarn install
    ```

3.  **Run in development mode**

    Set Development environment variable. This switches the app to use dev settings file instead of the normal settings file.
    This enables you to have the app installed and also run the app in development.
    ```bash
    set QWIK_ASK_DEV='true'
    ```

    Create a `dev_settings.json` file in the platform-specific app data directory:
    
    - **Windows**: `C:\Users\{username}\AppData\Roaming\com.qwikask\dev_settings.json`
    - **macOS**: `~/Library/Application Support/com.qwikask/dev_settings.json`
    - **Linux**: `~/.local/share/com.qwikask/dev_settings.json`

    **Sample `dev_settings.json`:**
    ```json
    {
      "general": {
        "auto_startup": false,
        "theme": "dark"
      },
      "shortcuts": {
        "toggle_launcher": "Alt+Shift+D"
      },
      "llm": {
        "provider": "gemini",
        "api_key": "your-api-key-here",
        "model": "gemini-2.5-flash",
        "system_prompt": "You are Quick Assist, a fast and helpful AI assistant. You provide concise, accurate, and actionable responses.\n\nGuidelines:\n- Be direct and concise - users want quick answers\n- Use markdown formatting for better readability\n- For code, always specify the language in code blocks\n- If a question is ambiguous, give the most likely answer first, then briefly mention alternatives\n- Avoid unnecessary pleasantries - get straight to the point"
      }
    }
    ```

    > **IMPORTANT**: Change the `toggle_launcher` shortcut to something different from your production app (e.g., `Alt+Shift+D` instead of `Alt+Shift+Space`), or the app won't be able to register the shortcut and will fail to start.

    ```bash
    yarn tauri dev
    ```
    This will fire up the Vite dev server and the Tauri window. Hot reload is active for frontend changes.

## Project Structure

- `src/` - The Vue 3 frontend.
    - `features/` - Feature-based architecture (chat, settings).
    - `shared/` - Reusable components and composables.
- `src-tauri/` - The Rust backend.
    - `src/` - Rust commands and system tray logic.
    - `tauri.conf.json` - Tauri configuration.

## Contribution Guidelines

1.  **Keep it clean.** Use Prettier and ESLint.
2.  **Keep it fast.** If your PR adds 200ms to startup time, I will cry.
3.  **Keep it lazy.** If a feature requires 5 clicks, can we do it in 1?

## Building for Production

To build the installer for your OS:

```bash
yarn tauri build
```

The artifacts will be in `src-tauri/target/release/bundle/`.

## Questions?

Open an issue. I usually check them when I'm avoiding other work. 😉
