# 画面遷移

## Routing Navigation
> https://reactnavigation.org/docs/getting-started

**構成図**
```
App.js
  AppNavigator---StackNavigator
                 |
                 -----HomeScreen
                 |
                 -----ArticleScreen
```

```
import { NavigationContainer } from '@react-navigation/native';
import { createStackNavigator } from '@react-navigation/stack';
import HomeScreen from '相対パス';

const Stack = createStackNavigator();

export default function App() {
  return (
    <NavigationContainer>
      <Stack.Navigator>
        <Stack.Screen name="Home" component={HomeScreen} /> HomeScreen componentを呼ぶ Vueでいうところの <router-link>
      </Stack.Navigator>
    </NavigationContainer>
  );
}
```

**header を消す**
```
<Stack.Screen name="Home" component={HomeScreen} / options={ headerShown: false }>
```


