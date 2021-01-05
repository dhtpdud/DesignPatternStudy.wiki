# 데코레이터 패턴 (Decorator pattern)
> 주어진 상황 및 용도에 따라 어떤 객체에 **책임을 덧붙이는 패턴** <sup>출처: [위키백과](https://ko.wikipedia.org/wiki/%EB%8D%B0%EC%BD%94%EB%A0%88%EC%9D%B4%ED%84%B0_%ED%8C%A8%ED%84%B4)</sup>

### 다이어그램
<img src = "https://github.com/dhtpdud/DesignPatternStudy/blob/main/Images/decorator-pattern_1.jpg"><sup>출처: [위키피디아](https://en.wikipedia.org/wiki/Decorator_pattern)</sup>

## 예제
### 커피 첨가물 추가<sup>C# 출처: Head First Design Patterns</sup>

**Component(추상) 클래스**
~~~~c#
public abstract class Beverage
{
	private BeverageSize size;

	public virtual string GetDescription()
	{
		return "알수없는 음료";
	}

	public BeverageSize Size
	{
		get
		{
			return size;
		}
		set
		{
			size = value;
		}
	}

	public abstract double Cost();
}
~~~~

**Concrete Component 클래스** - 음료 베이스
~~~~c#
public class Espresso : Beverage
{
	public Espresso()
	{ }

	public override double Cost()
	{
		return GetSize(base.Size);
	}

	public override string GetDescription()
	{
		return "에스프레소";
	}

	private double GetSize(BeverageSize size)
	{
		switch (size)
		{
			case BeverageSize.TALL:
				return 1.5;
			case BeverageSize.GRANDE:
				return 1.75;
			case BeverageSize.VENTI:
				return 3;
			default:
				return 1.50;
		}
	}

}
public class Decaf : Beverage
{
	public Decaf()
	{ }

	public override double Cost()
	{
		return 1.05;
	}

	public override string GetDescription()
	{
		return "디카페인 커피";
	}

}
public class HouseBlend : Beverage
{
	public HouseBlend()
	{ }

	public override double Cost()
	{
		return .89;
	}

	public override string GetDescription()
	{
		return "하우스 블렌드 커피";
	}

}
public class DarkRoast : Beverage
{
	public DarkRoast()
	{ }

	public override double Cost()
	{
		return .99;
	}

	public override string GetDescription()
	{
		return "다크 로스트 커피";
	}

}
~~~~

**Decorator(추상) 클래스**
~~~~c#
public abstract class CondimentDecorator : Beverage
{
	public CondimentDecorator()
	{ }
}
~~~~

**Concrete Decorator 클래스** - 첨가물
~~~~c#
public class Whip : CondimentDecorator
{
	Beverage beverage;

	public Whip(Beverage beverage)
	{
		this.beverage = beverage;
	}

	public override string GetDescription()
	{
		return beverage.GetDescription() + ", 휘핑";
	}

	public override double Cost()
	{
		return .20 + beverage.Cost();
	}
}
public class SteamedMilk : CondimentDecorator
{
	Beverage beverage;

	public SteamedMilk(Beverage beverage)
	{
		this.beverage = beverage;
	}

	public override string GetDescription()
	{
		return beverage.GetDescription() + ", 스팀 밀크";
	}

	public override double Cost()
	{
		return .10 + beverage.Cost();
	}
}
public class Soy : CondimentDecorator
{
	Beverage beverage;

	public Soy(Beverage beverage)
	{
		this.beverage = beverage;
	}

	public override string GetDescription()
	{
		return beverage.GetDescription() + ", 두유";
	}

	public override double Cost()
	{
		return .25 + beverage.Cost();
	}
}
public class Mocha : CondimentDecorator
{
	Beverage beverage;

	public Mocha(Beverage beverage)
	{
		this.beverage = beverage;
	}

	public override string GetDescription()
	{
		return beverage.GetDescription() + ", 모카";
	}

	public override double Cost()
	{
		return GetSize(base.Size);
	}

	private double GetSize(BeverageSize size)
	{
		switch (size)
		{
			case BeverageSize.TALL:
				return Convert.ToDouble(".10") +
					beverage.Cost();
			case BeverageSize.GRANDE:
				return Convert.ToDouble(".15") +
					beverage.Cost();
			case BeverageSize.VENTI:
				return Convert.ToDouble(".20") +
					beverage.Cost();
			default:
				return .20;

		}
	}

}
~~~~

**커피 사이즈 enum**
~~~~c#
public enum BeverageSize
{
	TALL,
	GRANDE,
	VENTI
}
~~~~

**메인 클래스**
~~~~c#
class MainClass
{
	static void Main(string[] args)
	{
		Beverage beverage = new Espresso();
		Console.WriteLine(beverage.GetDescription() + " $" + beverage.Cost());

		Beverage beverage2 = new DarkRoast();
		beverage2 = new Mocha(beverage2);
		beverage2 = new Mocha(beverage2);
		beverage2 = new Whip(beverage2);
		Console.WriteLine(beverage2.GetDescription() + " $" + beverage2.Cost());

		Beverage beverage3 = new HouseBlend();
		beverage3 = new Soy(beverage3);
		beverage3 = new Mocha(beverage3);
		beverage3 = new Whip(beverage3);
		Console.WriteLine(beverage3.GetDescription() + " $" + beverage3.Cost());
	}
}
~~~~

**출력 결과**
~~~~
에스프레소 $1.5
다크 로스트 커피, 모카, 모카, 휘핑 $1.3900000000000001
하우스 블렌드 커피, 두유, 모카, 휘핑 $1.4400000000000002
~~~~

### 원리
<img src = "https://github.com/dhtpdud/DesignPatternStudy/blob/main/Images/decorator-pattern_2.jpg" width = 40%><sup>출처: Head First Design Patterns</sup>