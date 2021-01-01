# 옵저버 패턴 (Observer pattern)
> 한 객체의 상태가 바뀌면 그 객체에 의존하는 다른 객체들한테 연락이 가고 자동으로 내용이 갱신되는 방식으로  **일대다(one-to-many) 의존성**을 정의하는 패턴.<sup>출처: Head first Design pattern</sup>

**푸시 방식**
- 주제가 데이터를 보내는 방식

**풀 방식**
- 옵저버가 원할 때 데이터를 가저오는 방식

### 다이어그램
<img src = "https://github.com/dhtpdud/DesignPatternStudy/blob/main/Images/observer-pattern_1.jpg"><sup>출처: [위키피디아](https://en.wikipedia.org/wiki/Observer_pattern)</sup>

## 예제
### Turn base RPG<sup>C#</sup>

**Subject(추상) 인터페이스**
~~~~c#
public interface ISubject
{
    public void RegisterObserver(IObserver o);
    public void RemoveObserver(IObserver o);
    public void NotifyObserver();
}
~~~~

**Observer(추상) 클래스**
~~~~c#
public abstract class IObserver
{
    public string name { get; protected set; }
    protected const float MAXHP = 100;
    protected float hp;
    public float HP 
    {
        get { return hp; } 
        protected set 
        { 
            hp = value;
            Console.WriteLine(name + "의 체력: " + hp);
        } 
    }

    public IObserver()
    {
        hp = MAXHP;
    }
    public void Damaged(float damage)
    {
        if (hp <= 0) return;
        Console.WriteLine(name + "은(는) " + damage + "데미지를 받았다!");
        HP -= damage;
        
        if (hp <= 0)
        {
            hp = 0;
            Console.WriteLine(name + "은(는) 쓰러졌다...");
        }
    }
    public void Attack(IObserver target, float attackDamage)
    {
        Console.WriteLine("\n" + name + "이(가) " + target.name + "을(를) 공격했다!");
        target.Damaged(attackDamage);
    }
    public void UpdateBurf(float hp)
    {
        this.HP += hp;
        if (this.hp > MAXHP)
            this.hp = MAXHP;
    }
}
~~~~

**Concrete Subject 클래스**
~~~~c#
public class Healer : IObserver, ISubject
{
    public List<IObserver> observers;

    public Healer(string name)
    {
        this.name = name;
        observers = new List<IObserver>();
    }
    public void NotifyObserver()
    {
        Console.WriteLine("\n" + name + "은(는) 파티치유 스킬을 사용했다!");
        foreach (IObserver observer in observers)
            observer.UpdateBurf(20);
    }

    public void RegisterObserver(IObserver o)
    {
        if (observers.Contains(o)) { Console.WriteLine(o.name + "은(는) 이미 파티원이다."); return; }

        observers.Add(o);
        Console.WriteLine(o.name + "이(가) 파티에 참가했다!");
    }

    public void RemoveObserver(IObserver o)
    {
        if (!observers.Contains(o)) { Console.WriteLine(o.name + "은(는) 에초에 파티원이 아니다."); return; }

        observers.Remove(o);
        Console.WriteLine(o.name + "이(가) 파티에 탈퇴했다...");
    }
}
~~~~

**Concrete Observer 클래스**
~~~~c#
public class SwordMan : IObserver
{
    public ISubject healer;
    public SwordMan(string name)
    {
        this.name = name;
    }
}
~~~~

**Main 클래스**
~~~~c#
class MainClass
{
    static void Main(string[] args)
    {
        ISubject healer = new Healer("힐러");
        IObserver swordMan1 = new SwordMan("인싸 검사1");
        IObserver swordMan2 = new SwordMan("인싸 검사2");
        IObserver swordMan3 = new SwordMan("아싸 검사");

        healer.RegisterObserver(swordMan1);
        healer.RegisterObserver(swordMan2);
        healer.RegisterObserver(swordMan3);

        healer.RemoveObserver(swordMan3);

        SwordMan monster = new SwordMan("몬스터");

        Console.WriteLine("\n※야생의 몬스터가 튀어나왔다!!※");

        monster.Attack(swordMan1, 50);
        monster.Attack(swordMan2, 50);
        monster.Attack(swordMan3, 50);

        healer.NotifyObserver();

        monster.Attack(swordMan1, 50);
        monster.Attack(swordMan2, 50);
        monster.Attack(swordMan3, 50);
    }
}
~~~~

**출력 결과**
~~~~
인싸 검사1이(가) 파티에 참가했다!
인싸 검사2이(가) 파티에 참가했다!
아싸 검사이(가) 파티에 참가했다!
아싸 검사이(가) 파티에 탈퇴했다...

※야생의 몬스터가 튀어나왔다!!※

몬스터이(가) 인싸 검사1을(를) 공격했다!
인싸 검사1은(는) 50데미지를 받았다!
인싸 검사1의 체력: 50

몬스터이(가) 인싸 검사2을(를) 공격했다!
인싸 검사2은(는) 50데미지를 받았다!
인싸 검사2의 체력: 50

몬스터이(가) 아싸 검사을(를) 공격했다!
아싸 검사은(는) 50데미지를 받았다!
아싸 검사의 체력: 50

힐러은(는) 파티치유 스킬을 사용했다!
인싸 검사1의 체력: 70
인싸 검사2의 체력: 70

몬스터이(가) 인싸 검사1을(를) 공격했다!
인싸 검사1은(는) 50데미지를 받았다!
인싸 검사1의 체력: 20

몬스터이(가) 인싸 검사2을(를) 공격했다!
인싸 검사2은(는) 50데미지를 받았다!
인싸 검사2의 체력: 20

몬스터이(가) 아싸 검사을(를) 공격했다!
아싸 검사은(는) 50데미지를 받았다!
아싸 검사의 체력: 0
아싸 검사은(는) 쓰러졌다...
~~~~