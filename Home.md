## Getting Started

To get started with flutter_cn_ui, follow these steps:

1. **Install fcnui**:
    - Install `fcnui` as a Dart global dependency by running the following command:

    ```bash
    dart pub global activate fcnui
    ```

   Note: You may need to restart the terminal or open a new one after installation.

2. **Initialize your Flutter project**:
    - Navigate to your Flutter project directory.
    - Run the following command to initialize flutter_cn_ui:

    ```bash
    fcnui init
    ```

   This command creates a `flutter_cn_ui.json` file, which is used to manage components, and prompts you to select the components library (default is `/lib/components`).

3. **Add flutter_cn_ui_package dependency**:
    - Inside your Flutter project, add `flutter_cn_ui_package` from pub.dev as a dependency. You can do this by running:

    ```bash
    flutter pub add flutter_cn_ui_package
    ```

4. **Wrap MaterialApp/CupertinoApp with ThemeProvider**:
    - Wrap your `MaterialApp` or `CupertinoApp` with `ThemeProvider` and configure it accordingly:

    ```dart
    ThemeProvider(
      builder: (context, vm) => MaterialApp(
        // Configure theme, dark theme, and theme mode as needed
        title: 'Your App Title',
        home: YourHomePage(),
      ),
    );
    ```

   Optionally, you can use `flutter_cn_theme` as your default theme. If not needed, simply wrap it.

5. **Start adding components**:
    - Begin adding components to your project by running the following command:

    ```bash
    fcnui add [component_name]
    ```

   Replace `[component_name]` with the name of the component you want to add.

That's it! You're now ready to leverage the power of flutter_cn_ui in your projects. Happy coding!