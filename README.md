# Flutter Web Custom URL Routing

This document explains how to use the custom URL routing system implemented for the Flutter web app.

## Overview

The app now supports custom URL paths that allow direct navigation to specific screens:

- `/u/<cardId>` → Opens ViewProfileScreen and passes cardId as a parameter
- `/signup/` → Opens SignupScreen
- `/login/` → Opens LoginScreen

## Implementation Details

### 1. Route Configuration

The routing is configured in `lib/main.dart` with:

```dart
MaterialApp(
  // ... other properties
  initialRoute: WebAppRouter.getInitialRoute(),
  routes: _appRoutes,
  onGenerateRoute: _onGenerateRoute,
)
```

### 2. Custom Route Generator

The `_onGenerateRoute` function handles dynamic routes:

```dart
Route<dynamic>? _onGenerateRoute(RouteSettings settings) {
  // Handle /u/:cardId route
  if (settings.name?.startsWith('/u/') == true) {
    final cardId = settings.name!.substring(3); // Remove '/u/' prefix
    if (cardId.isNotEmpty) {
      return MaterialPageRoute(
        settings: settings,
        builder: (context) => ViewProfileScreen(cardId: cardId),
      );
    }
  }
  
  // Handle other routes...
  return null;
}
```

### 3. Web Routing Utilities

#### `lib/utils/web_routing.dart`
Contains platform-specific web routing functions:
- `getCurrentPath()` - Get current browser pathname
- `parseCardIdFromPath()` - Extract cardId from `/u/<cardId>` paths
- `navigateTo()` - Navigate to new URL without page reload
- `setPageTitle()` - Set browser page title

#### `lib/utils/web_app_router.dart`
High-level routing logic:
- `getInitialRoute()` - Determine initial route based on current URL
- `navigateToProfile()` - Navigate to profile URL
- `navigateToSignup()` - Navigate to signup
- `navigateToLogin()` - Navigate to login

### 4. Platform-Specific Imports

The app uses conditional imports to avoid breaking mobile builds:

```dart
// Conditional import for web routing (only available in web builds)
import 'utils/web_app_router.dart' if (dart.library.io) 'utils/stub_web_router.dart';
```

- **Web builds**: Import `web_app_router.dart` with full functionality
- **Mobile builds**: Import `stub_web_router.dart` with no-op implementations

## Usage Examples

### Navigate to a Profile

```dart
// From any screen
ViewProfileScreen.navigateToProfile(context, 'abc123');

// Or use the web router directly (web only)
WebAppRouter.navigateToProfile('abc123');
```

### Navigate to Signup/Login

```dart
// Use existing Navigator methods
Navigator.pushNamed(context, 'signup');
Navigator.pushNamed(context, 'login');

// Or use web router (web only)
WebAppRouter.navigateToSignup();
WebAppRouter.navigateToLogin();
```

### Handle URL Changes

```dart
// Listen for browser back/forward navigation (web only)
WebRouting.addUrlChangeListener((String newPath) {
  // Handle URL change
  print('URL changed to: $newPath');
});
```

## URL Structure

### Profile URLs
- **Format**: `/u/<cardId>`
- **Example**: `/u/abc123`
- **Behavior**: Opens ViewProfileScreen with cardId parameter

### Signup URLs
- **Format**: `/signup` or `/signup/`
- **Behavior**: Opens SignupScreen

### Login URLs
- **Format**: `/login` or `/login/`
- **Behavior**: Opens LoginScreen

## Browser Navigation

The app supports:
- **Direct URL access**: Users can bookmark and directly access profile URLs
- **Browser back/forward**: Navigation history works correctly
- **Page titles**: Dynamic page titles based on current route
- **No page reloads**: Smooth navigation without full page refreshes

## Mobile Compatibility

- **Mobile builds**: All routing functions are no-ops, maintaining compatibility
- **Web builds**: Full routing functionality with browser integration
- **Conditional compilation**: Platform-specific code is automatically excluded

## Future Enhancements

1. **Profile Loading**: Implement actual profile loading by cardId in `_loadProfileByCardId`
2. **URL Validation**: Add validation for cardId format
3. **Error Handling**: Better error handling for invalid URLs
4. **SEO**: Add meta tags and structured data for better search engine support
5. **Analytics**: Track URL-based navigation for analytics

## Testing

To test the routing system:

1. **Web build**: Run `flutter run -d chrome`
2. **Direct URL access**: Navigate to `/u/test123` in browser
3. **Navigation**: Use browser back/forward buttons
4. **Bookmarks**: Test bookmarking profile URLs

## Troubleshooting

### Common Issues

1. **Routes not working**: Check `onGenerateRoute` is properly configured
2. **Mobile build errors**: Ensure stub files are properly implemented
3. **URL parsing errors**: Verify path format matches expected structure

### Debug Information

Enable debug mode to see routing information:
```dart
MaterialApp(
  debugShowCheckedModeBanner: true,
  // ... other properties
)
```
Finished documentaion. . . . . . Thanks for watching
