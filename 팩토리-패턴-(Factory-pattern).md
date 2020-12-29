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

**Product(추상) 클래스**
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
### 피자 가게 + 재료 공장<sup>C# (출처: Head First Design Patterns)</sup>

앞서 나온 `팩토리 메소드` 예제의 `피자 가게`를 그대로 사용하여 만들어 보겠다.

먼저, 기존 `피자 가게` 코드를 **수정**해야 한다.

#### 피자 가게 코드 수정

**Product(추상) 클래스**
~~~~c#
public abstract class Pizza
{
	#region Members
	private string name;
        // 재료  목차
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

**Product(추상) 클래스**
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
### 피자 가게 + 재료 공장<sup>C# (출처: Head First Design Patterns)</sup>

앞서 나온 `팩토리 메소드` 예제의 `피자 가게`를 그대로 사용하여 만들어 보겠다.

먼저, 기존 `피자 가게` 코드를 **수정**해야 한다.

#### 피자 가게 코드 수정

**Product(추상) 클래스**
~~~~c#
public abstract class Pizza
{
	#region Members
	private string name;
        // 재료 변수 타입 string형 → 참조형
	protected IDough dough;
	protected ISauce sauce;
	protected IVeggies[] veggies;
	protected ICheese cheese;
	protected IPepperoni pepperoni;
	protected IClams clam;
	#endregion//Members

	#region Name
	public string Name
	{
		get
		{
			return name;
		}
		set
		{
			name = value;
		}
	}
	#endregion//Name

	#region Constructor
	public Pizza()
	{ }
	#endregion//Constructor

	#region Prepare
	public abstract string Prepare();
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
}
~~~~

**Product 클래스**
~~~~c#
public class CheesePizza : Pizza
{
	#region Members
	IPizzaIngredientFactory ingredientFactory;
	#endregion//Members

	#region Constructor
	public CheesePizza(IPizzaIngredientFactory ingredientFactory)
	{
		this.ingredientFactory = ingredientFactory;
	}
	#endregion//Constructor

	#region Prepare
	public override string Prepare()
	{
		//팩토리 메소드 호출
		dough = ingredientFactory.CreateDough();
		sauce = ingredientFactory.CreateSauce();
		cheese = ingredientFactory.CreateCheese();

		StringBuilder sb = new StringBuilder();
		sb.Append("준비중: " + Name + "\n");
		sb.Append(dough.toString() + "\n");
		sb.Append(sauce.toString() + "\n");
		sb.Append(cheese.toString());

		return sb.ToString();
	}
	#endregion//Prepare
}
public class ClamPizza : Pizza
{
	#region Members
	IPizzaIngredientFactory ingredientFactory;
	#endregion//Members

	#region Constructor
	public ClamPizza(IPizzaIngredientFactory ingredientFactory)
	{
		this.ingredientFactory = ingredientFactory;
	}
	#endregion//Constructor

	#region Prepare
	public override string Prepare()
	{
		dough = ingredientFactory.CreateDough();
		sauce = ingredientFactory.CreateSauce();
		cheese = ingredientFactory.CreateCheese();
		clam = ingredientFactory.CreateClam();

		StringBuilder sb = new StringBuilder();
		sb.Append("준비중: " + Name + "\n");
		sb.Append(dough.toString() + "\n");
		sb.Append(sauce.toString() + "\n");
		sb.Append(cheese.toString() + "\n");
		sb.Append(clam.toString());

		return sb.ToString();
	}
	#endregion//Prepare
}
public class PepperoniPizza : Pizza
{
	#region Members
	IPizzaIngredientFactory ingredientFactory;
	#endregion//Members

	#region Constructor
	public PepperoniPizza(IPizzaIngredientFactory ingredientFactory)
	{
		this.ingredientFactory = ingredientFactory;
	}
	#endregion//Constructor

	#region Prepare
	public override string Prepare()
	{
		dough = ingredientFactory.CreateDough();
		sauce = ingredientFactory.CreateSauce();
		cheese = ingredientFactory.CreateCheese();
		pepperoni = ingredientFactory.CreatePepporoni();

		StringBuilder sb = new StringBuilder();
		sb.Append("준비중: " + Name + "\n");
		sb.Append(dough.toString() + "\n");
		sb.Append(sauce.toString() + "\n");
		sb.Append(cheese.toString() + "\n");
		sb.Append(pepperoni.toString());

		return sb.ToString();
	}
	#endregion//Prepare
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
	protected abstract Pizza CreatePizza(string type);    // 팩토리 메소드 선언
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
		Pizza pizza = null;
		IPizzaIngredientFactory ingredientFactory = new NYPizzaIngredientFactory();    // 추상 팩토리 선언 및 초기화

		switch (type)
		{
			case "cheese":
				pizza = new CheesePizza(ingredientFactory);
				pizza.Name = "뉴욕 스타일 치즈 피자";
				break;
			case "clam":
				pizza = new ClamPizza(ingredientFactory);
				pizza.Name = "뉴욕 스타일 조개 피자";
				break;
			case "pepperoni":
				pizza = new PepperoniPizza(ingredientFactory);
				pizza.Name = "뉴욕 스타일 페페로니 피자";
				break;
		}
		return pizza;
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
		Pizza pizza = null;
		IPizzaIngredientFactory ingredientFactory = new ChicagoPizzaIngredientFactory();    // 추상 팩토리 선언 및 초기화

		switch (type)
		{
			case "cheese":
				pizza = new CheesePizza(ingredientFactory);
				pizza.Name = "시카고 스타일 치즈 피자";
				break;
			case "clam":
				pizza = new ClamPizza(ingredientFactory);
				pizza.Name = "시카고 스타일 조개 피자";
				break;
			case "pepperoni":
				pizza = new PepperoniPizza(ingredientFactory);
				pizza.Name = "시카고 스타일 페페로니 피자";
				break;
		}
		return pizza;
	}
	#endregion//CreatePizza

}
~~~~

기존`피자 가게`예제 코드의 수정이 끝났다면,  
본격적인 `추상 팩토리` 예제를 작성해보자.

#### 재료 공장

**ProductA, B, C...(추상) 클래스**
~~~~c#
public interface IClams { string toString(); }
public interface IPepperoni { string toString(); }
public interface IVeggies { string toString(); }
public interface ICheese { string toString(); }
public interface ISauce { string toString(); }
public interface IDough { string toString(); }
~~~~

**ProductA, B, C... 클래스**
~~~~c#
public class FreshClams : IClams
{
    public string toString()
    {
		return "신선한 조개";
    }
}
public class RedPepper : IVeggies
{
    public string toString()
    {
		return "붉은 후추";
	}
}
public class Mushroom : IVeggies
{
    public string toString()
    {
		return "버섯";
	}
}
public class Onion : IVeggies
{
    public string toString()
    {
		return "양파";
	}
}
public class Garlic : IVeggies
{
    public string toString()
    {
		return "마늘";
	}
}
public class ReggianoCheese : ICheese
{
    public string toString()
    {
		return "레지아노";
	}
}
public class MarinaraSauce : ISauce
{
    public string toString()
    {
		return "마리나라 소스";
	}
}
public class ThinCrustDough : IDough
{
    public string toString()
    {
		return "얇은 크러스트 도우";
	}
}
public class FrozenClams : IClams
{
    public string toString()
    {
		return "냉동 조개";
	}
}
public class SlicedPepperoni : IPepperoni
{
    public string toString()
    {
		return "슬라이스 페페로니";
	}
}
public class EggPlant : IVeggies
{
    public string toString()
    {
		return "가지";
	}
}
public class Spinach : IVeggies
{
    public string toString()
    {
		return "시금치";
	}
}
public class BlackOlives : IVeggies
{
    public string toString()
    {
		return "올리브";
	}
}
public class MozzerellaCheese : ICheese
{
    public string toString()
    {
		return "모짜렐라";
	}
}
public class PlumTomatoSauce : ISauce
{
    public string toString()
    {
		return "자두 토마토 소스";
	}
}
public class ThickCrustDough : IDough
{
    public string toString()
    {
		return "두꺼운 크러스트 도우";
	}
}
~~~~

**AbstractFactory(추상) 클래스**
~~~~c#
public interface IPizzaIngredientFactory
{
	// 팩토리 메소드 선언
	IDough CreateDough();
	ISauce CreateSauce();
	ICheese CreateCheese();
	IVeggies[] CreateVeggies();
	IPepperoni CreatePepporoni();
	IClams CreateClam();
}
~~~~

**Factory 클래스**
~~~~c#
public class NYPizzaIngredientFactory : IPizzaIngredientFactory
{
	#region Constructor
	public NYPizzaIngredientFactory()
	{ }
	#endregion//Constructor

	#region IPizzaIngredientFactory Members

	// 팩토리 메소드 구현
	public IDough CreateDough()
	{
		return new ThinCrustDough();
	}

	public ISauce CreateSauce()
	{
		return new MarinaraSauce();
	}

	public ICheese CreateCheese()
	{
		return new ReggianoCheese();
	}

	public IVeggies[] CreateVeggies()
	{
		IVeggies[] veggies = { new Garlic(), new Onion(), new Mushroom(), new RedPepper() };
		return veggies;
	}

	public IPepperoni CreatePepporoni()
	{
		return new SlicedPepperoni();
	}

	public IClams CreateClam()
	{
		return new FreshClams();
	}

	#endregion
}
public class ChicagoPizzaIngredientFactory : IPizzaIngredientFactory
{
	#region Constructor
	public ChicagoPizzaIngredientFactory()
	{ }
	#endregion//Constructor

	#region ChicagoPizzaIngredientFactory Members

	// 팩토리 메소드 구현
	public IDough CreateDough()
	{
		return new ThickCrustDough();
	}

	public ISauce CreateSauce()
	{
		return new PlumTomatoSauce();
	}

	public ICheese CreateCheese()
	{
		return new MozzerellaCheese();
	}

	public IVeggies[] CreateVeggies()
	{
		IVeggies[] veggies = { new BlackOlives(), new Spinach(), new EggPlant() };
		return veggies;
	}

	public IPepperoni CreatePepporoni()
	{
		return new SlicedPepperoni();
	}

	public IClams CreateClam()
	{
		return new FrozenClams();
	}

	#endregion
}
~~~~

**메인 클래스**
~~~~c#
class MainClass
{
    static void Main(string[] args)
    {
	// Client 선언 및 초기화
        PizzaStore nyStore = new NYPizzaStore();
        PizzaStore chicagoStore = new ChicagoPizzaStore();

        Pizza pizza1 = nyStore.OrderPizza("cheese");
        Pizza pizza2 = chicagoStore.OrderPizza("pepperoni");
    }
}
~~~~

***

# 두 패턴의 공통점과 차이점