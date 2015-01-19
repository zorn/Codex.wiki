# Unanswered Questions

Feel free to answer questions in place. However, let Zorn move the question to the "Resolved Questions" section once he is happy with the answer. 

### Q: How is `==` implemented at a language level? How does this differ from NSObject-based classes?

---- 

# Answered

### Q: Is there any concern that I could create a simple struct, make two instances of it with the same values, append them, one by one to an Array but then when I try to do a find() with the second instance I end up with the first match index instead of the second?

A: One closer inspection I don't think this is the case. Woops.
### Q: Is a Swift Int a class or a struct? Should I be expected to store these in a Swift Array? 

A: Int is a struct. Yes feel free to store them in Swift Arrays.

### Q: Can you store structs in a SwiftArray?

A: Yes. `Structs` are first class, if not the prefered way to handle objects. Feel free to store them in Swift Arrays.

### Q: When should I be using an NSArray vs Array?

A: For now, I'm trying to model all core models as Swift and leaning on core Swift features like Array. In cases where I might be interacting with Cocoa systems I may write wrapper tools around them.


### Q: Should I be subclassing from NSObject?

AS mentioned above, I'm trying to use pure Swift things so no, but I'm sure they'll be exceptions.