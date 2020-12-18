# ISP (인터페이스 분리 원칙)
인터페이스를 상속 받았을 때, 자신이 사용하지 않는 메소드는 구현하지 말아야 한다.

***

다양한 기능을 가지고 있는 **한개의 인터페이스**보다,  
단일 기능을 가지고 있는 **여러 인터페이스**를 구현하는것이 낫다는 말이다.

***
## 위반 예제
### 이칙 연산 계산기
~~~~
interface Arithmetic {
    fun plus(a: Int, b: Int): Int
    fun minus(a: Int, b: Int): Int
    fun multipy(a: Int, b: Int): Int
    fun div(a: Int, b: Int): Int
}

class CalculatorPM: Arithmetic {
    override fun plus(a: Int, b: Int) = a + b
    override fun minus(a: Int, b: Int) = a - b
    override fun multipy(a: Int, b: Int) = throw NotSupportedException("multipy")
    override fun div(a: Int, b: Int) = throw NotSupportedException("div")
}

class CalculatorMD : Arithmetic {
    override fun plus(a: Int, b: Int) = throw NotSupportedException("plus")
    override fun minus(a: Int, b: Int) = throw NotSupportedException("minus")
    override fun multipy(a: Int, b: Int) = a * b
    override fun div(a: Int, b: Int) = a / b
}
~~~~

Arithmetic 인터페이스는 모든 사칙연산 기능을 가지고 있다.  
∴Arithmetic를 상속받는 클래스들은 모든 사칙연산 메소드를 구현해야 한다.  
  
그러나,  
CalculatorPM 클래스는 **덧셈와 뺄셈 만**을 지원하고,  
CalculatorMD 클래스는 **곱셈과 나눗셈 만**을 지원한다.

**∴해당 코드는 ISP에 위배된다.**

그렇다면 어떻게 고쳐야 할까?

~~~~
interface Plus { fun plus(a: Int, b: Int): Int }
interface Minus { fun minus(a: Int, b: Int): Int }
interface Multipy{ fun multipy(a: Int, b: Int): Int }
interface Div { fun div(a: Int, b: Int): Int }

class CalculatorPM : Plus, Minus {
    override fun plus(a: Int, b: Int) = a + b
    override fun minus(a: Int, b: Int) = a - b
}

class CalculatorMD : Multipy, Div {
    override fun multipy(a: Int, b: Int) = a * b
    override fun div(a: Int, b: Int) = a / b
}
~~~~

이렇게 해서, 각각의 연산 기능을 각각의 인터페이스로 분리하여,  
이칙 연산 클래스가 원하는 기능만 상속, 구현할 수 있게 되었다.