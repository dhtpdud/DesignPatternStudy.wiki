### 목차
1. [팩토리 메소드 패턴](#팩토리-메소드-패턴-factory-method-pattern)
2. [추상 팩토리 패턴](#추상-팩토리-패턴-abstract-factory-pattern)
3. [두 패턴의 공통점과 차이점](#두-패턴의-공통점과-차이점)

***

# 팩토리 메소드 패턴 (Factory method pattern)
> **객체 생성을 캡슐화**하는 패턴이다.<sup>출처:[기계인간 John Grib](https://johngrib.github.io/wiki/factory-method-pattern/#%EC%9A%94%EC%95%BD)</sup>


### 다이어그램
<img src = "https://github.com/dhtpdud/DesignPatternStudy/blob/main/Images/factory_method-pattern_1.jpg"><sup>출처: [위키피디아](https://en.wikipedia.org/wiki/Factory_method_pattern)</sup>
## 예제
### 피자 가게<sup>C# (출처: Head First Design Patterns)</sup>

**Product(추상) 인터페이스**
~~~~c#
public abstract class Pizza
{
	#region Members
	protected string name;
	protected string dough;
	protected string sauce;
	protected ArrayList toppings = new ArrayList();
	#endregion//Members

	#region Constructor
	public Pizza()
	{ }
	#endregion//Constructor

	#region Prepare
	public string Prepare()
	{
		StringBuilder sb = new StringBuilder();

		sb.Append("피자 준비중: " + name + "\n");
		sb.Append("도우: " + dough + "\n");
		sb.Append("소스: " + sauce + "\n");
		sb.Append("토핑 추가:" + "\n");

		foreach (string topping in toppings)
		{
			sb.Append("\t" + topping + "\n");
		}

		return sb.ToString();
	}
	#endregion//Prepare

	#region Bake
	public virtual string Bake()
	{
		return "350°에서 25분간 굽습니다. \n";
	}
	#endregion//Bake

	#region Cut
	public virtual string Cut()
	{
		return "피자를 삼각형 모양으로 자릅니다. \n";
	}
	#endregion//Cut

	#region Box
	public virtual string Box()
	{
		return "피자를 피자박스로 포장합니다. \n";
	}
	#endregion//Box

	#region GetName
	public string GetName()
	{
		return name;
	}
	#endregion//GetName
}
~~~~
**Product 클래스**
~~~~c#
public class NYStyleCheesePizza : Pizza
{
	#region Constructor
	public NYStyleCheesePizza()
	{
		name = "뉴욕 스타일의 소스와 치즈 피자";
		dough = "얇은 크러스트 도우";
		sauce = "마리나라 소스";

		toppings.Add("강판에 갈은 레지아노 치즈");
	}
	#endregion
}
public class ChicagoStyleCheesePizza : Pizza
{
	#region Constructor
	public ChicagoStyleCheesePizza()
	{
		name = "시카고 스타일 Deep Dish 치즈 피자";
		dough = "엄청 두꺼운 크러스트 도우";
		sauce = "자두 토마토 소스";

		toppings.Add("쭉쭉 찢은 모짜렐라 치즈");
	}
	#endregion//Constructor

	#region Cut
	public override string Cut()
	{
		//base.Cut ();
		return "피자를 사각형 모양으로 자릅니다. \n";
	}
	#endregion//Cut

}
~~~~

**Creator(추상) 클래스**
~~~~c#
public abstract class PizzaStore
{
	#region Constructor
	public PizzaStore()
	{ }
	#endregion//Constructor

	#region OrderPizza
	public Pizza OrderPizza(string type)
	{
		Pizza pizza;

		pizza = CreatePizza(type);    // 팩토리 메소드 호출

		Console.WriteLine(pizza.Prepare());
		Console.WriteLine(pizza.Bake());
		Console.WriteLine(pizza.Cut());
		Console.WriteLine(pizza.Box());

		return pizza;
	}
	#endregion//OrderPizza

	#region CreatePizza
	protected abstract Pizza CreatePizza(string type);
	#endregion//CreatePizza
}
~~~~

**Creator 클래스**
~~~~c#
public class NYPizzaStore : PizzaStore
{
	#region Constructor
	public NYPizzaStore()
	{ }
	#endregion//Constructor

	#region CreatePizza
	protected override Pizza CreatePizza(string type)    // 팩토리 메소드 구현
	{
		if (type.Equals("cheese"))
		{
			return new NYStyleCheesePizza();
		}
		else return null;
	}
	#endregion//CreatePizza
}
public class ChicagoPizzaStore : PizzaStore
{
	#region Constructor
	public ChicagoPizzaStore()
	{ }
	#endregion//Constructor

	#region CreatePizza
	protected override Pizza CreatePizza(string type)    // 팩토리 메소드 구현
	{
		if (type.Equals("cheese"))
		{
			return new ChicagoStyleCheesePizza();
		}
		else return null;
	}
	#endregion//CreatePizza
}
~~~~

**메인 클래스**
~~~~c#
class MainClass
{
    static void Main(string[] args)
    {
        PizzaStore nyStore = new NYPizzaStore();
        PizzaStore chicagoStore = new ChicagoPizzaStore();

        Pizza pizza1 = nyStore.OrderPizza("cheese");
        Pizza pizza2 = chicagoStore.OrderPizza("cheese");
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

***

# 두 패턴의 공통점과 차이점