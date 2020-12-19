# LSP (리스코프 치환 원칙)
> 자료형A, 자료형B<sup>(A를 상속받음)</sup>  
상위 개체인 A가 자신의 하위 개체인 B로 교체(치환)되어도, 작동에 문제가 없어야 한다.

***

## 위반 예제<sup>C#</sup>
### Square-Rectangle Problem (정사각형-직사각형 문제)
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
~~~~
해당 코드를 보면,  
직사각형에서는 ```SetWidth(double w)```와 ```SetHeight(double h)```를 이용해 ```가로```와 ```세로```의 **길이를 각각 따로 설정한다.**

하지만, 정사각형에서는 ```SetWidth(double w)```와 ```SetHeight(double h)```의 기능이 바뀌게 되는데,  
둘 중 어떤 메소드를 호출하던, ```가로```와 ```세로```의 **길이를 한번에 수정한다**는 것이다.

**길이를 각각 따로 변경한다**고 설명한 직사각형의 ```SetWidth(double w)```와 ```SetHeight(double h)```의 사후 조건을 무력화(위반)한다.  
<sup>🛑LSP위반</sup>
