# DIP ([의존](#의존이란) 역전 원칙)
>1. 상위 모듈은 하위 모듈에 의존해서는 안된다. 상위 모듈과 하위 모듈 모두 추상화에 의존해야 한다.  
>2. 추상화는 세부 사항에 의존해서는 안된다. 세부사항이 추상화에 의존해야 한다.

***

## 예제
![DIP 예시](https://github.com/dhtpdud/DesignPatternStudy/blob/main/Images/DIP_1.jpg "DIP 예시") 
[출처](https://defacto-standard.tistory.com/113 "그림 출처")  
변하기 쉬운 것 = 장난감  
변하기 어려운 것 = 아이가 장난감을 가지고 놀 사실
~~~~java
public class Kid {
    private Toy toy;

    public void setToy(Toy toy) {
        this.toy = toy;
    }

    public void play() {
        System.out.println(toy.toString());
    }
}
~~~~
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
public class Main{
    public static void main(String[] args) {
        Toy t = new Robot();
        Kid k = new Kid();
        k.setToy(t);
        k.play();
    }
}
~~~~

***
# 주석
## 의존이란?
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