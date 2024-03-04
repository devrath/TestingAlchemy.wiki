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

## `Test`
```kotlin
class UsingUnMergedTreeDemoKtTest {
    
    @get:Rule
    val composeTestRule = createComposeRule()
    
    @Test
    fun myTest() {
        
        composeTestRule.setContent {
            UsingUnMergedTreeDemo()
        }
        
        composeTestRule.onRoot().printToLog("TAG")

    }
    
}
```

## `Output`
```kotlin
printToLog:
                                                                                                    Printing with useUnmergedTree = 'false'
                                                                                                    Node #1 at (l=0.0, t=66.0, r=325.0, b=198.0)px
                                                                                                     |-Node #2 at (l=0.0, t=77.0, r=325.0, b=187.0)px
                                                                                                       Focused = 'false'
                                                                                                       Role = 'Button'
                                                                                                       ContentDescription = '[our tag]'
                                                                                                       Text = '[Hello, World]'
                                                                                                       Actions = [OnClick, RequestFocus, SetTextSubstitution, ShowTextSubstitution, ClearTextSubstitution, GetTextLayoutResult]
                                                                                                       MergeDescendants = 'true'
```