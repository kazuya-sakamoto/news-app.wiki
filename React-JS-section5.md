## React Native Component .js 型
```
import *** from "***"

const styles = StyleSheet.create({});

const ***  = () => {
  return (
     //JSX記載
  )
};

export default ***;
```

## Props 親子間のデータの受け渡し
**親**
```
export default function App() {
  return (
    <ListItem title="React.js" />
  )
}

```
**子**
```
const ListItem = ({ title }) => {
  return (
    <Text style={ styles.title }>{ title }</Text>
  )
};
```

### dummy data 取り扱い
Dummy の Json 型 data から取り出す
```
import articles from ***;

export default function App() {
  const items = articles.map((article, index) => {
    return (
      <ListItem
        imageURL={ article.urlToImage }
        key={ index }
      />
    )
  })
  return (
    <View style={ styles.container }>{ items }</View>
  )
}
```

## FlatList 上下にスクロールができるようにする
> https://reactnative.dev/docs/flatlist#__docusaurus

```
import { StyleSheet, View, FlatList } import "react-native";
import articles from ***;

export default function App() {
  const items = articles.map((article, index) => {
    return (
      <ListItem
        imageURL={ article.urlToImage }
        key={ index }
      />
    )
  })
  return (
    <View style={ styles.container }>
      <FlatList
        data={ articles }
        renderItem={({ item }) => (
          <ListItem
            imageURL={ item.urlToImage }
          />
        )}
        keyExtractor={(item, index) => index.toString()}
      />
    </View>
  )
}
```

### SafeAreaView iPhone11時にデバイスにかぶらないように

```
import { StyleSheet, View, FlatList, SafeAreaView } import "react-native";
import articles from ***;

※上記続き
    <View ❌
    <SafeAreaView style={ styles.container }>
      <FlatList
        data={ articles }
        renderItem={({ item }) => (
          <ListItem
            imageURL={ item.urlToImage }
          />
        )}
        keyExtractor={(item, index) => index.toString()}
      />
    </SafeAreaView>
```


