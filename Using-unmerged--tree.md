## **Code**
```kotlin
@Composable
fun UsingUnMergedTreeDemo() {

    Button(
        modifier = Modifier.semantics { contentDescription = "our tag" },
        onClick = {}) {
        Text(text = "Hello")
        Text(text = "World")
    }

}
```

## `Print the hierarchy`
