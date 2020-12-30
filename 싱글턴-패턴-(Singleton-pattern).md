# 싱글턴 패턴 (Singleton pattern)
> **특정 클래스**에 대해서 **객체 인스턴스가 하나만** 만들어질 수 있도록 해주는 패턴.<sup>출처: Head First Design Pattern</sup>

> **해당 패턴을 따르는 클래스**는, 생성자가 여러 차례 호출되더라도 실제로 생성되는 **객체는 하나**이고 최초 생성 이후에 호출된 생성자는 **최초의 생성자가 생성한 객체를 리턴**한다.<sup>출처: [위키백과](https://ko.wikipedia.org/wiki/%EC%8B%B1%EA%B8%80%ED%84%B4_%ED%8C%A8%ED%84%B4)</sup>

### 다이어그램
<img src = "https://github.com/dhtpdud/DesignPatternStudy/blob/main/Images/singleton-pattern_1.png" width=40%><sup>출처: [위키백과](https://ko.wikipedia.org/wiki/%EC%8B%B1%EA%B8%80%ED%84%B4_%ED%8C%A8%ED%84%B4)</sup>
## 예제
~~~~c#
public sealed class Singleton
{
    public static Singleton Instance { get; } = new Singleton();

    private Singleton() { }
}
~~~~