# 스트래티지 패턴 (Strategy pattern)
> 전략 패턴(strategy pattern) 또는 정책 패턴(policy pattern)은 **실행 중**에 **알고리즘을 선택**할 수 있게 하는 행위 소프트웨어 디자인 패턴이다.<sup>출처: [위키백과](https://ko.wikipedia.org/wiki/%EC%A0%84%EB%9E%B5_%ED%8C%A8%ED%84%B4)</sup>

***
## 다이어그램
<img src = "https://github.com/dhtpdud/DesignPatternStudy/blob/main/Images/strategy_pattern_1.jpg"><sup>출처: [위키백과](https://ko.wikipedia.org/wiki/%EC%A0%84%EB%9E%B5_%ED%8C%A8%ED%84%B4)</sup>

## 예제
### 오리 날다

**전략(추상) 인터페이스**
~~~~c#
public interface FlyStrategy { public void fly(); }
~~~~

**전략 클래스**
~~~~c#
public class FlyNoWayStategy : FlyStrategy
{
    public void fly()
    {
        Console.WriteLine("이 오리는 날 수 없습니다.");
    }
}
public class FlyWithWingStrategy : FlyStrategy
{
    public void fly()
    {
        Console.WriteLine("오리가 날아갑니다.");
    }
}
public class FlyWithRocketStrategy : FlyStrategy
{
    public void fly()
    {
        Console.WriteLine("오리가 로켓을 달고, 날아갑니다!");
    }
}
~~~~

**행위자(추상) 클래스**
~~~~c#
public abstract class Duck
{
    private FlyStrategy fly;

    public void swim()
    {
        Console.WriteLine("오리가 헤엄을 칩니다.");
    }

    public void Fly()
    {
        this.fly.fly();
    }

    public void setFly(FlyStrategy fly)
    {
        this.fly = fly;
    }
}
~~~~

**행위자 클래스**
~~~~c#
public class MallardDuck : Duck
{

}

public class ToyDuck : Duck
{

}
~~~~

**메인 클래스**
~~~~c#
class MainClass
{
    static void Main(string[] args)
    {
        
        Duck mallard = new MallardDuck();// 청둥 오리
        mallard.setFly(new FlyWithWingStrategy());

        
        Duck toy = new ToyDuck();// 장난감 오리
        toy.setFly(new FlyNoWayStategy());


        mallard.Fly();// 오리가 날아갑니다.
        toy.Fly();// 이 오리는 날 수 없습니다.


        toy.setFly(new FlyWithRocketStrategy());// 로켓으로 날도록 전략 변경!
        toy.Fly();// 오리가 로켓을 달고, 날아갑니다!

    }
}
~~~~