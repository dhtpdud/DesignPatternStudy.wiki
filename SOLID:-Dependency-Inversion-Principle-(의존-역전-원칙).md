# DIP (의존<sup name="a1">[[1]](#f1)</sup> 역전 원칙)
>1. 상위수준에 위치한 개체는 하위수준에 위치한 개체에 의존해서는 안된다. **상위개체, 하위개체 모두 추상화에 의존**해야 한다.  
>2. 추상화는 세부 사항에 의존해서는 안된다. 세부사항이 추상화에 의존해야 한다.

***

## 위반 예제
### [만능 버튼<sup>C#</sup>](https://github.com/dhtpdud/DesignPatternStudy/wiki/%EC%BB%A4%EB%A7%A8%EB%93%9C-%ED%8C%A8%ED%84%B4-%28Command-pattern%29/_edit#%EB%A7%8C%EB%8A%A5-%EB%B2%84%ED%8A%BCc)
### 아이와 장난감<sup>Java</sup>
장난감을 가지고 노는 아이를 만들어보겠다.

<img src = "https://github.com/dhtpdud/DesignPatternStudy/blob/main/Images/DIP_1.jpg" width="40%">

해당 다이어그램대로 코드를 짜보겠다.

~~~~java
public class Robot{
    public String toString() {
        return "로봇을 가지고 놉니다.";
    }
}
public class Car{...}
public class Lego{...}
~~~~
~~~~java
public class Kid {
    private Robot robot;
    private Car car;
    private Lego lego;

    public Kid(Robot robot, Car car, Lego lego)
    {
        this.robot = robot;
        this.car = car;
        this.lego = lego;
    }

    public void playRobot() {
        System.out.println(robot.toString());
    }
    public void playCar() {
        System.out.println(car.toString());
    }
    public void playLego() {
        System.out.println(lego.toString());
    }
}
~~~~
~~~~java
public class Main{
    public static void main(String[] args) {

        Kid kid = new Kid(new Robot(), new Car(), new Lego());

        kid.playRobot();

        kid.playCar();
    }
}
~~~~

상위수준의 개체인 Kid클래스가 하위수준의 개체인 장난감클래스들에게 의존하고있다.<sup>🛑DIP위반</sup>

이렇게 되면, 3장난감 말고도 비행기, 기차 등 새로운 장난감이 들어올 때마다, 매번 Kid 클래스에 새로운 장난감을 선언하고, 생성자 매개변수 추가, 초기화 코드 추가까지 해주어야 한다.<sup>🛑[OCP](https://github.com/dhtpdud/DesignPatternStudy/wiki/SOLID:-Open-Closed-Principle-(%EA%B0%9C%EB%B0%A9-%ED%8F%90%EC%87%84-%EC%9B%90%EC%B9%99) "개방-패쇄 원칙")위반</sup>

**그렇다면 어떻게 고쳐야 할까?**

<img src = "https://github.com/dhtpdud/DesignPatternStudy/blob/main/Images/DIP_2.jpg" width="40%">


~~~~java
public class Robot extends Toy {
    public String toString() {
        return "로봇을 가지고 놉니다.";
    }
}
public class Car extends Toy{...}
public class Lego extends Toy{...}
~~~~
~~~~java
public class Kid {
    private Toy toy;

    // setter를 통해, 의존성 주입을 실천하였다.
    public void setToy(Toy toy) {
        this.toy = toy;
    }

    public void play() {
        System.out.println(toy.toString());
    }
}
~~~~
~~~~java
public class Main{
    public static void main(String[] args) {
        Toy t = new Robot();
        Kid k = new Kid();
        k.setToy(t);
        k.play();
        //로봇을 가지고 놉니다.

        t = new Car();
        k.setToy(t);
        k.play();
        //자동차를 가지고 놉니다.
    }
}
~~~~

Toy이라는 추상 클래스 또는 인터페이스를 만들어, 장난감에 해당하는 클래스들은 Toy를 상속 받도록 만들었다.  
그리고 Kid클래스는 Toy라는 추상 개체에게 의존하게 된다.  
또한, Kid객체가 생성됐을 때만 초기화할 수 있었던 장난감들을, setter(```.setToy(Toy toy);```)메소드를 이용해 언제, 어디서든 **의존성 주입**<sup name="a2">[[2]](#f2)</sup>을 할 수 있다.

이로써, 새로운 장난감이 생겨도 유연하게 대처할 수 있게되었다.

***

### 각주
## <b name="f1"><sup>[1]</sup></b>의존이란?[[↻]](#a1)
> 누구에게 의존한다. = 스스로 할 수 없다.  
∴ 누군가가 일을 대신 해주어야 한다.
### 예제
~~~~java
public class PC {
    private Game game;
    private Internet internet;

    public void setGame(Game game) {
        this.game = game ;
    }
    public void setInternet(Internet internet) {
        this.internet = internet;
    }

    public void playGame() {
        game.play();
    }
    public void surfInternet() {
        internet.surf();
    }
}
~~~~
해당 예제의 경우 PC는 Internet과 Game에 의존하고 있다.

## <b name="f2"><sup>[2]</sup></b>의존성 주입(Dependency Injection)이란?[[↻]](#a2)
>  하나의 객체가 다른 객체의 의존성을 제공하는 테크닉이다.  
"의존성"은 예를 들어 서비스로 사용할 수 있는 객체이다.  
클라이언트가 어떤 서비스를 사용할 것인지 지정하는 대신, 클라이언트에게 무슨 서비스를 사용할 것인지를 말해주는 것이다.
<sup>출처: [위키백과](https://ko.wikipedia.org/wiki/%EC%9D%98%EC%A1%B4%EC%84%B1_%EC%A3%BC%EC%9E%85)</sup>

쉽게말해  
**클래스가** 어떤 개체에 의존할 것인지 **직접 지정하는 것**이 아닌,  
**클래스에게** 어떤 개체를 의존할 것인지 **말해주는 것**이다.