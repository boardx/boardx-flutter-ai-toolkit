# Flutter AI Toolkit

The **Flutter AI Toolkit** is a set of AI chat-related widgets designed to make it easy to add an AI chat window to your Flutter app. It is organized around an abstract LLM provider API, allowing you to easily swap out different LLM services or implement your own.

## Features

*   **Multi-turn chat:** Maintains context across multiple interactions (when supported by the provider).
*   **Streaming responses:** Displays AI responses in real-time as they're generated.
*   **Rich text display:** Supports formatted text and Markdown in chat messages using `flutter_markdown_plus`.
*   **Voice input:** Allows users to input prompts using speech (requires platform permissions).
*   **Multimedia attachments:** Enables sending and receiving various media types (images, files, etc.).
*   **Custom styling:** Offers extensive customization via `LlmChatViewStyle`.
*   **Pluggable LLM support:** Implement the `LlmProvider` interface to connect to any LLM service (Gemini, OpenAI, Anthropic, etc.).
*   **Cross-platform support:** Compatible with Android, iOS, Web, and macOS.

## Getting Started

### 1. Installation

If you are using the stable version from [pub.dev](https://pub.dev):

```yaml
dependencies:
  boardx_flutter_ai_toolkit: ^1.0.0
```

If you are developing locally or using a modified version:

```yaml
dependencies:
  boardx_flutter_ai_toolkit:
    path: ./path/to/flutter-ai-core
```

### 2. Basic Usage (with EchoProvider)

For quick prototyping or testing, you can use the built-in `EchoProvider`, which simply repeats your message back to you.

```dart
import 'package:flutter/material.dart';
import 'package:boardx_flutter_ai_toolkit/boardx_flutter_ai_toolkit.dart';

void main() => runApp(const MaterialApp(home: ChatPage()));

class ChatPage extends StatelessWidget {
  const ChatPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('AI Chat')),
      body: LlmChatView(
        provider: EchoProvider(),
      ),
    );
  }
}
```

### 3. Implementing a Custom Provider

To connect to a real LLM like Google Gemini or OpenAI, implement the `LlmProvider` interface:

```dart
class MyLLMProvider extends LlmProvider {
  @override
  Stream<String> sendMessageStream(String prompt, {Iterable<Attachment>? attachments}) async* {
    // 1. Call your AI API here
    // 2. Yield chunks of text as they arrive
    yield "This is a response from my custom LLM.";
  }

  @override
  Iterable<ChatMessage> get history => _history;
  
  // Implement history management and Listenable logic...
  final List<ChatMessage> _history = [];
}
```

## Device Permissions

Ensure your app has the necessary permissions for advanced features:

*   **Network Access:** Required for all LLM interactions.
    *   **Android**: Add `<uses-permission android:name="android.permission.INTERNET"/>` to `AndroidManifest.xml`.
    *   **macOS**: Enable `com.apple.security.network.client` in your entitlements.
*   **Microphone Access:** Required for voice input. Follow the setup for [`package:record`](https://pub.dev/packages/record).
*   **Image/File Selection:** Follow instructions for [`package:image_picker`](https://pub.dev/packages/image_picker) and [`package:file_selector`](https://pub.dev/packages/file_selector).

## Customization

The `LlmChatView` can be styled extensively:

```dart
LlmChatView(
  provider: EchoProvider(),
  style: LlmChatViewStyle(
    backgroundColor: Colors.grey[100],
    chatInputStyle: ChatInputStyle(
      backgroundColor: Colors.white,
      borderRadius: BorderRadius.circular(20),
    ),
  ),
)
```

## Feedback

As you use this package, please [log issues and feature requests](https://github.com/boardx/boardx-flutter-ai-toolkit.git/issues). We want your feedback to make the AI Toolkit as robust and useful as possible!
