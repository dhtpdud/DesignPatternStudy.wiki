1. 팩토리 메소드 패턴
2. 추상 팩토리 패턴

***

# 팩토리 메소드 패턴 (Factory method pattern)
> **객체 생성을 캡슐화**하는 패턴이다.<sup>출처:[기계인간 John Grib](https://johngrib.github.io/wiki/factory-method-pattern/#%EC%9A%94%EC%95%BD)</sup>


### 다이어그램
<img src = "https://github.com/dhtpdud/DesignPatternStudy/blob/main/Images/factory_method-pattern_1.jpg"><sup>출처: [위키피디아](https://en.wikipedia.org/wiki/Factory_method_pattern)</sup>
## 예제
### 피자 공장<sup>Java</sup>

**Product(추상) 인터페이스**
~~~~java
interface Pizza {
    public void prepare();
    public void bake();
    public void box();
}
~~~~
**Product 클래스**
~~~~java
public class NYStyleCheesePizza extends Pizz {
    public NYStyleCheesePizza() {
        name = "NY Style Sauce and Cheese Pizza";
        dough = "Thin Crust Dough";
        sauce = "Marinara Sauce";

        toppings.add("Grated Reggiano Cheese");
    }
}
public class ChicagoStyleCheesePizzaextends Pizz {
    public ChicagoStyleCheesePizza() {
        name = "Chicago Style Deep Dish Cheese Pizza";
        dough = "Extra Thick Crust Dough";
        sauce = "Plum Tomato Sauce";

        toppings.add("Shredded Mozzarella Cheese");
    }
    void cut() {
        System.out.println("Cutting the pizza into square slices");
    }
}
//... 기타 등등 피자
~~~~

**Creator(추상) 클래스**
~~~~java
abstract class PizzaStore {
    public Pizza orderPizza(String type) {
        Pizza pizza = createPizza(type);    // factory method 사용
        pizza.prepare();
        pizza.bake();
        pizza.box();
        return pizza;
    }

    // factory method
    abstract Pizza createPizza(String type);
}
~~~~

**Creator 클래스**
~~~~java
class NYPizzaStore extends PizzaStore {
    @Override
    Pizza createPizza(String type) {
        if ("cheese".equals(type)) {
            return new NYStyleCheesePizza();
        } else if ("pepperoni".equals(type)) {
            return new NYStylePepperoniPizza();
        }
        return null;
    }
}

class ChicagoPizzaStore extends PizzaStore {
    @Override
    Pizza createPizza(String type) {
        if ("cheese".equals(type)) {
            return new ChicagoStyleCheesePizza();
        } else if ("pepperoni".equals(type)) {
            return new ChicagoStylePepperoniPizza();
        }
        return null;
    }
}
~~~~

**메인 클래스**
~~~~java
class MainClass
{
    static void main(string[] args)
    {
        PizzaStore nyStore = new NYPizzaStore();
        PizzaStore chicagoStore = new ChicagoPizzaStore();

        Pizza pizza1 = nyStore.orderPizza("cheese");
        Pizza pizza2 = chicagoStore.orderPizza("pepperoni");
    }
}
~~~~
***
# 추상 팩토리 패턴 (Abstract factory pattern)
> 



### 다이어그램
<img src = "https://github.com/dhtpdud/DesignPatternStudy/blob/main/Images/Abstract_factory-pattern_1.jpg"><sup>출처: [위키피디아](https://en.wikipedia.org/wiki/Abstract_factory_pattern)</sup>
## 예제
~~~~c#
~~~~