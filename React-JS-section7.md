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
<Stack.Screen 
  name="Home" 
  component={HomeScreen}
  options={ headerShown: false }
/>
```

## 画面遷移実装
- componentの作成
- AppNavigator.js に以下を追加

```
<Stack.Screen
  name="Article"
  component={ ArticleScreen }
/>
```

## タッチしたときに発火させる TouchableOpacity
> https://reactnative.dev/docs/touchableopacity

**ListItem.js**

```
import { StyleSheet, Text, View, Image, TouchableOpacity } from 'react-native';

const ListItem = ({ imageUrl, title, author, onPress }) => { //propsを使用し、onPressされた後の処理は親で記載
  return (
    <TouchableOpacity style={styles.itemContainer} onPress={onPress}> 
      <View style={styles.leftContainer}>
        {!! imageUrl &&( 
          <Image
            style={{ width: 100, height: 100 }}
            source={{uri: imageUrl}} 
          />
        )}
        </View>
      <View style={styles.rightContainer}>
        <Text numberOfLines={3} style={styles.text}>{/* 3行以上は..... */}
        {title}
        </Text>
        <Text style={styles.subText}>{author}</Text>
      </View>
    </TouchableOpacity>
  )
}
```

## 画面間の移動 Moving Between Screen

> https://reactnavigation.org/docs/navigating/

**Home.js**

```
export default HomeScreen = ({ navigation }) => { //props で navigation を受け取る
.........
  <ListItem
    imageUrl={ item.urlToImage }
    title={ item.title }
    author={ item.author }
    onPress={() => navigation.navigate("Article")} // AppNavigater.js で指定した Name
  />
```

## 画面間のパラメータの受け渡し
> https://reactnavigation.org/docs/params

**親**
```
onPress={() => navigation.navigate("Article", { article: item })} //第二引数に 渡したいオブジェクトを指定する
```

**小**
```
export default ArticleScreen = ({route}) => {
  const {article} = route.params;
  //console.log(article) 値が渡ってきたかの確認用
.......

  return (
    <SafeAreaView style={ styles.container }>
      <ClipButton onPress={ toggleClip } enabled={ isClipped() } />
      <WebView
        source={{uri: article.url}} // 指定する
      />
    </SafeAreaView>
  );
}
```



