# Redux

**状態を管理するライブラリー**

```
**component** → **Action** (dispatch) → **Reducer** (New State) → **Store** → **component**
                (Type / Payload)        (old State と Action を下に)  
```

### install 2つ
```
npm install redux react-redux
```

### Action の 実装

1) Store フォルダー直下に, actions フォルダーを作成する
2) actions フォルダー直下に, user.js を作成する

**user.js**

```
// ! ADD CLIP Action
export const addClip = ({ clip }) => {
  return {
    type: 'ADD_CLIP', //Type
    clip, //Payload
  }
}

// ! DELETE CLIP Action
export const deleteClip = ({ clip }) => {
  return {
    type: 'DELETE_CLIP',
    clip,
  };
};
```

### Reducer の 実装

1) Store フォルダー直下に, reducers フォルダーを作成する
2) reducers フォルダー直下に, user.js を作成する

**user.js**

```
const initialState = { //初期値を設定
  clips: []
}

const reducer = ( state = initialState, action ) => { //action と old State を受け取る
  switch (action.type) {
    case 'ADD_CLIP':
      return {
        ...state, //前回の state を 展開
        clips: [...state.clips, action.clip] // (old states === state.clips) action.clip今回追加したいClip
      };
    case 'DELETE_CLIP':
      return {
        ...state,
        clips: state.clips.filter(clip => clip.url !== action.clip.url), // filter 条件にあった新たな配列を返す
      };
    default:
      return state;
  }
};

export default reducer;

```

### Store の 実装

1) Store フォルダー直下に, index.js ファイルを作成する

```
store ------------ user ----- clips[]
              |
               --- ...
              |
               --- ...
```

**index.js**

```
import { createStore, combineReducers } from 'redux';
import userReducer from './reducers/user';
import { composeWithDevTools } from  'redux-devtools-extension';

// ツリー構造を作成する
const rootReducer = combineReducers ({
  user: userReducer // 作成した userReducerを展開する
})

const store = createStore(rootReducer, composeWithDevTools()); //createStore rootを定義する //デベロッパーツールのimport

export default store;
```
**combineReducersとは**
- 各reducerを呼び出して初期状態を取り出す
- 初期状態をまとめて初期状態ツリーを作る
- reducerの処理をまとめたcombination関数を返す

**実際にアプリケーションで使えるようにする**


**App.js**

```
import React from 'react';
import AppNavigator from './navigation/AppNavigator'
import { Provider } from 'react-redux'; //Provider 
import store from './store'; //前回作成した store を import

export default function App() {
  return (
    <Provider store={ store }>
      <AppNavigator/>
    </Provider>
  );
}
```

## ADD_CLIP  DELETE_CLIP
> https://react-redux.js.org/api/hooks

**ArticleScreen.js**

```
import { useDispatch } from 'react-redux';
import {addClip, deleteClip} from "../store/actions/user";

export default ArticleScreen = ({ route }) => {
  ...
  const dispatch = userDispatch(); // dispatch を宣言する

  return (
    ......
    <TouchableOpacity onPress{() => { dispatch(addClip({ clip: article })) }}> Action を Dispatch する。 Payload clip を渡す
      <Text>AddClip</Text>
    </TouchableOpacity>
    <TouchableOpacity onPress{() =>  { dispatch(deleteClip({ clip: article })) }}>
      <Text>DeleteClip</Text>
    </TouchableOpacity>
  )
}
```

## 下にタブボタンを作成する 
> https://reactnavigation.org/docs/bottom-tab-navigator/

**ClipScreen の作成**

```
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import ClipScreen from '../screens/ClipScreen';


const Tab = createBottomTabNavigator();

const HomeStack = () => {
  return (
    <Stack.Navigator>
    <Stack.Screen
      name="Home"
      component={ HomeScreen }
      options={{ headerShown: false }}
    />
    <Stack.Screen
      name="Article"
      component={ ArticleScreen }
    />
  </Stack.Navigator>
  )
}

const ClipStack = () => {
  return (
    <Stack.Navigator>
      <Stack.Screen name="Clip" component={ ClipScreen }/>
      <Stack.Screen name="Article" component={ ArticleScreen }/>
    </Stack.Navigator>
  )
}

export default AppNavigator = () => {
  return (
    <NavigationContainer>
      <Tab.Navigator>
        <Tab.Screen name="Home" component={ HomeStack }/>
        <Tab.Screen name="Clip" component={ ClipStack }/>
      </Tab.Navigator>
    </NavigationContainer>
  );
}

```

## FontAwesome の導入

```
import { FontAwesome } from '@expo/vector-icons';

const screenOption = ({ route }) => ({
  tabBarIcon: ({ color, size }) => {
    let iconName;

    if (route.name === 'Home') {
      iconName = "home";
    } else if (route.name === 'Clip') {
      iconName = "bookmark"
    }

    // You can return any component that you like here!
    return <FontAwesome name={iconName} size={size} color={color} />;
  },
})
```

## ClipScreen に 保存済みの ニュースを表示する

```
import { useSelector } from "react-redux"
import { FlatList } from 'react-native-gesture-handler';
import ListItem from '../components/ListItem';

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: '#fff',
  },
})

export default ClipScreen = ({navigation}) => {
  const user = useSelector(state => state.user)
  const { clips } = user;
  return (
    <SafeAreaView style={ styles.container }>
      <FlatList
        data={ clips }
        renderItem={({ item }) => (
          <ListItem
            imageUrl={ item.urlToImage }
            title={ item.title }
            author={ item.author }
            onPress={() => 
              navigation.navigate("Article", { article: item })
            } //*component.name
          />
        )}
        keyExtractor={(item, index) => index.toString()}
      />
    </SafeAreaView>
  );
};
```

