# LSP (리스코프 치환 원칙)
> 자료형A, 자료형B<sup>(A를 상속받음)</sup>  
상위 개체인 A가 자신의 하위 개체인 B로 교체(치환)되어도, 교체(치환)전에 해왔던 동작을 문제없이 수행해야한다.

***

* 자식 클래스는 최소한 자신의 부모 클래스에서 가능한 행위는 수행할 수 있어야 한다.
* LSP를 만족하면, 프로그램에서 부모 클래스의 인스턴스 대신에 자식 클래스의 인스턴스로 대체해도 프로그램의 의미는 변하지 않는다.

## 위반 예제
### Square-Rectangle Problem (정사각형-직사각형 문제)<sup>C#</sup>
~~~~c#
//직사각형
public class Rectangle
{
    protected double width;
    protected double height;
     
    public virtual void SetWidth(double w)
    {
        this.width= w;
    }
 
    public virtual void SetHeight(double h)
    {
        this.height= h;
    }
}

//정사각형(직사각형을 상속받는다.)
public class Square : Rectangle
{
    public override void SetWidth(double w)
    {
        base.width= w;
        base.height= w;
    }
    public override void SetHeight(double h)
    {
        base.width= h;
        base.height= h;
    }
}

class Program
{
    static void Main(string[] args)
    {
        Rectangle rectangle = new Rectangle();
        rectangle.SetWidth(10);
        rectangle.SetHeight(5);
        Console.WriteLine("사각형1의 넓이는?: "+ rectangle.getArea());

        rectangle = new Square();
        rectangle.SetWidth(10);
        rectangle.SetHeight(5);
        Console.WriteLine("사각형2의 넓이는?: " + rectangle.getArea());
    }
}
~~~~
**출력결과**
~~~~
사각형1의 넓이는?: 50
사각형2의 넓이는?: 25
~~~~

해당 코드를 보면,  
직사각형에서는 ```SetWidth(double w)```와 ```SetHeight(double h)```를 이용해 ```가로```와 ```세로```의 **길이를 각각 따로 설정한다.**

하지만, 정사각형에서는 ```SetWidth(double w)```와 ```SetHeight(double h)```의 기능이 바뀌게 되는데,  
둘 중 어떤 메소드를 호출하던, ```가로```와 ```세로```의 **길이를 한번에 수정한다.**

**길이를 각각 따로 변경한다**고 설명한 직사각형의 ```SetWidth(double w)```와 ```SetHeight(double h)```의 사후 조건을 무력화(위반)한다.<sup>출처: [위키백과](https://ko.wikipedia.org/wiki/%EB%A6%AC%EC%8A%A4%EC%BD%94%ED%94%84_%EC%B9%98%ED%99%98_%EC%9B%90%EC%B9%99#%EC%A0%84%ED%98%95%EC%A0%81%EC%9D%B8_%EC%9C%84%EB%B0%98)</sup>  <sup>🛑LSP위반</sup>