# Week 1: 值类型 vs 引用类型 - 每日10题练习

## Day 1: 基础概念理解

### 题目1
**问题：** 以下哪些是Swift中的值类型？
A) String  B) Array  C) UIView  D) Int  E) Dictionary

**答案：** A, B, D, E
**解析：** UIView是class，属于引用类型；其他都是值类型

### 题目2
**问题：** 下面代码的输出是什么？
```swift
var a = 10
var b = a
b = 20
print(a)
```

**答案：** 10
**解析：** Int是值类型，b = a时进行拷贝，修改b不影响a

### 题目3
**问题：** 以下代码中，point2的x值是多少？
```swift
struct Point {
    var x: Int
    var y: Int
}
var point1 = Point(x: 1, y: 2)
var point2 = point1
point1.x = 10
```

**答案：** 1
**解析：** struct是值类型，赋值时拷贝，修改point1不影响point2

### 题目4
**问题：** 下面代码的输出是什么？
```swift
class Person {
    var name: String
    init(name: String) { self.name = name }
}
var person1 = Person(name: "Alice")
var person2 = person1
person1.name = "Bob"
print(person2.name)
```

**答案：** "Bob"
**解析：** class是引用类型，person2和person1指向同一对象

### 题目5
**问题：** 什么是写时复制（Copy-on-Write）？

**答案：** 一种优化技术，多个变量共享同一数据时不立即拷贝，只有在修改时才进行真正的拷贝
**解析：** Swift的Array、Dictionary等集合类型使用COW优化性能

### 题目6
**问题：** 下面代码中，修改arr2是否会影响arr1？
```swift
var arr1 = [1, 2, 3]
var arr2 = arr1
arr2.append(4)
```

**答案：** 不会
**解析：** Array是值类型，虽然使用COW，但修改时会触发拷贝

### 题目7
**问题：** inout参数的作用是什么？

**答案：** 允许函数修改传入的值类型参数，实现引用传递的效果
**解析：** 通过inout可以让值类型参数在函数内被修改

### 题目8
**问题：** 下面代码能否编译通过？
```swift
struct Counter {
    var count = 0
    func increment() {
        count += 1
    }
}
```

**答案：** 不能
**解析：** 需要添加mutating关键字才能在struct方法中修改属性

### 题目9
**问题：** 以下哪个说法是正确的？
A) 值类型总是在栈上分配
B) 引用类型总是在堆上分配
C) 值类型可能在堆上分配
D) 以上都不对

**答案：** C
**解析：** 值类型可能在栈或堆上分配，取决于具体情况

### 题目10
**问题：** 什么时候应该使用struct而不是class？

**答案：** 当数据相对简单、不需要继承、希望值语义时使用struct
**解析：** struct适合表示简单数据模型，class适合复杂对象和需要引用语义的场景

---

## Day 2: 深入理解拷贝机制

### 题目1
**问题：** 下面代码执行后，original和copy是否指向同一内存地址？
```swift
var original = [1, 2, 3]
var copy = original
```

**答案：** 是的（在修改前）
**解析：** COW机制下，未修改时共享同一内存

### 题目2
**问题：** 如何验证两个Array是否共享同一内存？

**答案：** 使用withUnsafeBufferPointer获取内存地址比较
**解析：** 可以通过内存地址判断是否共享数据

### 题目3
**问题：** 下面代码中，何时发生真正的拷贝？
```swift
var arr1 = [1, 2, 3]
var arr2 = arr1  // 这里？
arr2.append(4)   // 还是这里？
```

**答案：** arr2.append(4)时
**解析：** COW在写操作时才触发拷贝

### 题目4
**问题：** 以下代码的输出是什么？
```swift
struct Container {
    var items: [Int]
}
var container1 = Container(items: [1, 2])
var container2 = container1
container2.items.append(3)
print(container1.items.count)
```

**答案：** 2
**解析：** struct拷贝时，内部的Array也会独立拷贝

### 题目5
**问题：** mutating关键字的作用是什么？

**答案：** 标记可以修改struct或enum实例属性的方法
**解析：** 值类型的方法默认不能修改属性，需要mutating声明

### 题目6
**问题：** 下面代码能否编译？
```swift
let point = Point(x: 1, y: 2)
point.x = 10
```

**答案：** 不能
**解析：** let声明的值类型实例是不可变的

### 题目7
**问题：** 如何让struct的计算属性可以修改存储属性？

**答案：** 在setter中使用mutating
**解析：** 计算属性的setter如果修改存储属性需要mutating

### 题目8
**问题：** 下面代码的行为是什么？
```swift
struct Person {
    var name: String
    mutating func changeName(to newName: String) {
        name = newName
    }
}
let person = Person(name: "Alice")
person.changeName(to: "Bob")
```

**答案：** 编译错误
**解析：** let声明的实例不能调用mutating方法

### 题目9
**问题：** 值类型的嵌套引用类型会如何表现？
```swift
struct Wrapper {
    var object: SomeClass
}
```

**答案：** 拷贝Wrapper时，object仍然是引用，指向同一实例
**解析：** 值类型包含引用类型时，引用本身被拷贝，但指向的对象不变

### 题目10
**问题：** 如何实现深拷贝包含引用类型的值类型？

**答案：** 手动实现拷贝构造器，递归拷贝所有引用类型属性
**解析：** 需要自定义拷贝逻辑来实现真正的深拷贝

---

## Day 3: 性能和内存考量

### 题目1
**问题：** 大型struct和小型class，哪个性能更好？

**答案：** 取决于使用场景，大型struct拷贝开销大，小型class分配开销小
**解析：** 需要根据具体使用模式权衡

### 题目2
**问题：** 什么情况下值类型会在堆上分配？

**答案：** 当值类型被引用类型持有，或者在闭包中捕获时
**解析：** 值类型不总是在栈上，也可能在堆上

### 题目3
**问题：** COW的优势是什么？

**答案：** 减少不必要的拷贝，节省内存，提高性能
**解析：** 在只读场景下避免拷贝开销

### 题目4
**问题：** 下面哪种写法性能更好？
```swift
// A
func processArray(_ arr: [Int]) { ... }

// B  
func processArray(_ arr: inout [Int]) { ... }
```

**答案：** B（如果需要修改），A（如果只读）
**解析：** inout避免拷贝，但只读时普通传值更安全

### 题目5
**问题：** 如何减少值类型的拷贝开销？

**答案：** 使用inout参数、借用检查、合理设计数据结构
**解析：** 多种技术可以优化值类型性能

### 题目6
**问题：** 值类型的等价性比较用什么？

**答案：** ==操作符，比较值是否相等
**解析：** 值类型关注内容相等性

### 题目7
**问题：** 引用类型的等价性比较有哪两种？

**答案：** ==（内容相等）和===（引用相等）
**解析：** 引用类型可以比较内容或引用

### 题目8
**问题：** 下面代码的输出是什么？
```swift
class Box {
    var value: Int
    init(value: Int) { self.value = value }
}
let box1 = Box(value: 10)
let box2 = Box(value: 10)
print(box1 == box2)  // 假设实现了==
print(box1 === box2)
```

**答案：** true, false
**解析：** 内容相等但不是同一对象

### 题目9
**问题：** 什么是值语义和引用语义？

**答案：** 值语义关注内容，引用语义关注身份标识
**解析：** 不同的语义模型适用于不同场景

### 题目10
**问题：** 如何选择使用值类型还是引用类型？

**答案：** 考虑数据复杂度、共享需求、继承需求、性能要求
**解析：** 多个因素需要综合考虑

---

## Day 4: 实际应用场景

### 题目1
**问题：** 设计一个坐标点，应该用struct还是class？为什么？

**答案：** struct，因为坐标是简单数据，适合值语义
**解析：** 几何数据通常用值类型表示

### 题目2
**问题：** 设计一个用户对象，应该用struct还是class？为什么？

**答案：** class，因为用户有身份标识，需要引用语义
**解析：** 实体对象通常用引用类型

### 题目3
**问题：** 下面的Model设计有什么问题？
```swift
struct User {
    var profile: UserProfile  // class
    var settings: UserSettings // class
}
```

**答案：** 混合了值类型和引用类型，可能导致意外的共享
**解析：** 应该保持一致的语义模型

### 题目4
**问题：** 如何设计一个不可变的配置对象？

**答案：** 使用struct，所有属性用let声明
**解析：** 值类型天然支持不可变性

### 题目5
**问题：** 什么时候在struct中使用class属性？

**答案：** 当需要共享可变状态或复杂对象时
**解析：** 有时需要混合使用，但要谨慎设计

### 题目6
**问题：** 下面的缓存设计有什么问题？
```swift
struct Cache {
    var data: [String: Any]
    mutating func set(key: String, value: Any) {
        data[key] = value
    }
}
```

**答案：** 每次修改都会拷贝整个缓存，性能差
**解析：** 缓存应该用引用类型实现

### 题目7
**问题：** 如何在SwiftUI中正确使用值类型？

**答案：** State和Binding用于值类型，ObservableObject用于引用类型
**解析：** SwiftUI有特定的状态管理模式

### 题目8
**问题：** 网络请求的Response模型应该用什么类型？

**答案：** struct，因为是数据传输对象，适合值语义
**解析：** DTO通常用值类型

### 题目9
**问题：** 单例模式应该用什么类型实现？

**答案：** class，因为需要全局唯一的身份标识
**解析：** 单例需要引用语义

### 题目10
**问题：** 如何设计一个线程安全的计数器？

**答案：** 使用class配合锁机制，或者使用actor
**解析：** 共享可变状态需要引用类型和同步机制

---

## Day 5: 高级概念和最佳实践

### 题目1
**问题：** 什么是独占访问（Exclusive Access）？

**答案：** Swift的内存安全机制，确保同时只有一个地方可以修改内存
**解析：** 防止数据竞争和内存安全问题

### 题目2
**问题：** 下面代码有什么问题？
```swift
var array = [1, 2, 3]
array.swapAt(0, array.count - 1)
```

**答案：** 没有问题，这是安全的
**解析：** swapAt方法内部处理了独占访问

### 题目3
**问题：** 什么是借用检查（Borrow Checking）？

**答案：** 编译时检查，确保值的生命周期和访问安全
**解析：** 类似Rust的借用检查概念

### 题目4
**问题：** inout参数有什么限制？

**答案：** 不能传递常量、字面量或计算属性
**解析：** inout需要可变的存储位置

### 题目5
**问题：** 如何实现值类型的写时复制？

**答案：** 使用私有引用类型存储数据，在修改时检查引用计数
**解析：** COW的实现原理

### 题目6
**问题：** 什么是值类型的身份危机？

**答案：** 值类型包含引用类型时，拷贝行为变得复杂
**解析：** 混合类型设计的常见问题

### 题目7
**问题：** 如何设计一个既有值语义又能共享数据的类型？

**答案：** 使用COW模式，内部用引用类型存储，外部表现为值类型
**解析：** 高级设计模式

### 题目8
**问题：** 值类型的方法调用开销如何？

**答案：** 通常很小，可能被内联优化
**解析：** 编译器优化很重要

### 题目9
**问题：** 什么时候值类型会发生隐式拷贝？

**答案：** 传参、赋值、修改时（COW情况下）
**解析：** 了解拷贝时机很重要

### 题目10
**问题：** 如何测试COW是否生效？

**答案：** 使用Instruments或内存地址比较
**解析：** 性能测试和验证方法

---

## Day 6: 错误案例分析

### 题目1
**问题：** 下面代码有什么问题？
```swift
struct Person {
    var name: String
    var friends: [Person]
}
```

**答案：** 可能导致深拷贝性能问题
**解析：** 递归值类型结构需要谨慎设计

### 题目2
**问题：** 这个设计有什么问题？
```swift
struct Database {
    var connection: DatabaseConnection // class
    var cache: [String: Any]
}
```

**答案：** 拷贝Database时connection被共享，可能导致意外行为
**解析：** 混合类型的陷阱

### 题目3
**问题：** 下面的代码会发生什么？
```swift
var numbers = [1, 2, 3]
let backup = numbers
numbers.removeAll()
print(backup)
```

**答案：** 输出[1, 2, 3]，backup不受影响
**解析：** 值类型的独立性

### 题目4
**问题：** 这个实现有什么性能问题？
```swift
struct Matrix {
    var data: [[Double]]
    
    func multiply(_ other: Matrix) -> Matrix {
        // 大量计算
        return result
    }
}
```

**答案：** 大型矩阵拷贝开销巨大
**解析：** 大型值类型的性能考虑

### 题目5
**问题：** 下面的代码有什么问题？
```swift
struct Config {
    static var shared = Config()
    var settings: [String: Any]
}
```

**答案：** 值类型的单例没有意义，每次访问都是拷贝
**解析：** 值类型不适合单例模式

### 题目6
**问题：** 这个观察者模式实现有什么问题？
```swift
struct EventManager {
    var observers: [Observer] // protocol
}
```

**答案：** 值类型不适合观察者模式，拷贝时观察者关系断裂
**解析：** 某些模式需要引用语义

### 题目7
**问题：** 下面的缓存实现有什么问题？
```swift
struct ImageCache {
    var images: [String: UIImage]
    
    mutating func cache(_ image: UIImage, for key: String) {
        images[key] = image
    }
}
```

**答案：** 每次修改都拷贝整个缓存，内存和性能都有问题
**解析：** 缓存应该用引用类型

### 题目8
**问题：** 这个状态机设计有什么问题？
```swift
struct StateMachine {
    var currentState: State
    
    mutating func transition(to newState: State) {
        currentState = newState
    }
}
```

**答案：** 如果State是复杂类型，拷贝开销大；状态转换可能需要引用语义
**解析：** 状态机的设计考虑

### 题目9
**问题：** 下面的代码会导致什么问题？
```swift
struct Container {
    var items: [AnyObject]
}
```

**答案：** 值类型包含引用类型数组，拷贝时引用被共享
**解析：** 类型混合的复杂性

### 题目10
**问题：** 这个设计有什么问题？
```swift
struct User {
    var id: UUID
    var profile: UserProfile
    
    static func == (lhs: User, rhs: User) -> Bool {
        return lhs.id == rhs.id
    }
}
```

**答案：** 只比较ID忽略了其他属性，违反了值类型的语义
**解析：** 值类型应该比较所有相关属性

---

## Day 7: 综合复习和实战

### 题目1
**问题：** 设计一个游戏中的玩家位置系统，应该如何选择类型？

**答案：** Position用struct（值类型），Player用class（引用类型）
**解析：** 根据语义选择合适的类型

### 题目2
**问题：** 实现一个高效的大型数据集合，应该如何设计？

**答案：** 使用COW模式，内部引用类型存储，外部值类型接口
**解析：** 平衡性能和易用性

### 题目3
**问题：** 下面哪个实现更好？为什么？
```swift
// A
struct Point3D {
    var x, y, z: Double
}

// B
class Point3D {
    var x, y, z: Double
    init(x: Double, y: Double, z: Double) {
        self.x = x; self.y = y; self.z = z
    }
}
```

**答案：** A更好，3D点是数学概念，适合值语义
**解析：** 几何和数学对象通常用值类型

### 题目4
**问题：** 如何实现一个既能值传递又能引用传递的API？

**答案：** 提供两个版本，或使用inout参数
**解析：** 灵活的API设计

### 题目5
**问题：** 在多线程环境中，值类型有什么优势？

**答案：** 天然线程安全，每个线程有独立拷贝
**解析：** 并发编程的优势

### 题目6
**问题：** 如何优化包含大量小对象的值类型？

**答案：** 考虑使用引用类型，或者重新设计数据结构
**解析：** 性能优化策略

### 题目7
**问题：** 什么时候应该违反"优先使用值类型"的原则？

**答案：** 需要身份标识、继承、大型数据、共享状态时
**解析：** 原则的例外情况

### 题目8
**问题：** 如何测试值类型的拷贝性能？

**答案：** 使用XCTest的性能测试，测量拷贝时间
**解析：** 性能测试方法

### 题目9
**问题：** 设计一个配置管理系统，如何平衡值类型和引用类型？

**答案：** 配置数据用值类型，管理器用引用类型
**解析：** 系统设计的权衡

### 题目10
**问题：** 总结值类型vs引用类型的选择标准。

**答案：** 
- 值类型：简单数据、数学概念、不可变性、线程安全
- 引用类型：复杂对象、身份标识、继承、共享状态
**解析：** 综合判断标准

---

## 📊 第一周学习总结

### 知识点覆盖
- ✅ 基础概念理解
- ✅ 拷贝机制深入
- ✅ 性能和内存考量
- ✅ 实际应用场景
- ✅ 高级概念和最佳实践
- ✅ 错误案例分析
- ✅ 综合复习和实战

### 每日练习建议
1. 先做题，记录答案
2. 对照正确答案
3. 手写代码验证
4. 总结知识点
5. 记录疑问点

### 下周预告
Week 2将深入学习ARC内存管理和系统底层知识。

**坚持每天练习，30天后你将完全掌握这些核心概念！**