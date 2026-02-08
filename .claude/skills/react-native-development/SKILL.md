---
name: ReactNative Development
description: Implement ReactNative mobile applications with native module integration and cross-platform patterns
---

# ReactNative Development

## Description

Implement cross-platform mobile applications using ReactNative with TypeScript. This skill covers project setup, navigation, native module integration, platform-specific code, mobile UI patterns, and performance optimization for iOS and Android.

## Users

This skill belongs exclusively to `agents/frontend/mobile-engineer.md`

## Core Knowledge

### Project Structure

```
src/
├── components/
│   ├── common/              # Shared mobile UI components
│   │   ├── Button.tsx
│   │   ├── Card.tsx
│   │   └── Loading.tsx
│   └── features/
│       ├── Auth/
│       └── Profile/
├── navigation/
│   ├── RootNavigator.tsx
│   ├── AuthStack.tsx
│   └── MainTabs.tsx
├── screens/
│   ├── LoginScreen.tsx
│   ├── HomeScreen.tsx
│   └── ProfileScreen.tsx
├── hooks/
│   ├── useAuth.ts
│   └── useStorage.ts
├── services/
│   ├── api.ts
│   └── storage.ts           # AsyncStorage wrapper
├── store/
│   └── ...
├── types/
│   └── navigation.types.ts
├── utils/
│   └── platform.ts          # Platform-specific helpers
└── App.tsx
```

### Navigation (React Navigation)

```tsx
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';

type RootStackParamList = {
  Login: undefined;
  Home: undefined;
  Profile: { userId: number };
};

const Stack = createNativeStackNavigator<RootStackParamList>();

export const RootNavigator = () => (
  <NavigationContainer>
    <Stack.Navigator initialRouteName="Login">
      <Stack.Screen name="Login" component={LoginScreen} />
      <Stack.Screen name="Home" component={HomeScreen} />
      <Stack.Screen name="Profile" component={ProfileScreen} />
    </Stack.Navigator>
  </NavigationContainer>
);
```

### Platform-Specific Code

```tsx
import { Platform, StyleSheet } from 'react-native';

const styles = StyleSheet.create({
  shadow: Platform.select({
    ios: {
      shadowColor: '#000',
      shadowOffset: { width: 0, height: 2 },
      shadowOpacity: 0.1,
      shadowRadius: 4,
    },
    android: {
      elevation: 4,
    },
  }),
});

// Platform-specific file: use .ios.tsx / .android.tsx
// components/DatePicker.ios.tsx
// components/DatePicker.android.tsx
```

### Mobile-Specific Patterns

1. **FlatList for long lists**: Use `FlatList` with `keyExtractor` and `getItemLayout` for performance
2. **Keyboard handling**: Use `KeyboardAvoidingView` with `behavior="padding"` (iOS) or `behavior="height"` (Android)
3. **Safe areas**: Wrap screens in `SafeAreaView` for notch/status bar handling
4. **Gesture handling**: Use `react-native-gesture-handler` for swipe, pinch, and drag
5. **Offline support**: Cache API responses with MMKV or AsyncStorage

### Performance Optimization

- Use `React.memo` for list item components
- Use `useMemo` and `useCallback` to prevent unnecessary re-renders
- Use `InteractionManager.runAfterInteractions` for deferred heavy computations
- Optimize images: use `resizeMode`, serve appropriate sizes, cache with `react-native-fast-image`
- Avoid inline styles in render (use `StyleSheet.create`)

## Quality Checkpoints

- [ ] App runs on both iOS and Android without platform-specific crashes
- [ ] Navigation types are fully typed (no `any` in route params)
- [ ] FlatList used for all scrollable lists (no ScrollView with map)
- [ ] Keyboard behavior tested on both platforms
- [ ] Safe area handling present on all screens
- [ ] Tests written before implementation (TDD)

## Example

### Input

"Build a login screen with email/password, form validation, and biometric authentication option"

### Output

LoginScreen component with: TextInput fields with validation (email format, password length), KeyboardAvoidingView, biometric auth check via `react-native-biometrics`, loading state, error display, and navigation to Home on success. Tests for form validation logic and auth hook.
