이 작은 튜토리얼 안에서는 Capability의 기초와 더불어 TileEntity 안에서의 Capability의 구현, 그리고 그의 사용에 대해 다룹니다. 모드 간 상호작용을 다루는 작은 섹션 또한 존재합니다.
기준 버전은 1.16입니다. 하지만 적어도 Capability에 대한 부분은 1.13까지 적용 가능하며, 1.12 이하 또한 `LazyOptional`을 제외하면 참고 가능합니다.

# Capability의 필요성
먼저 근본으로 돌아가서, 왜 Capability가 필요한지에 대해서부터 되짚어 봅시다. 여러분은 블럭과 타일엔티티의 구조를 대충 이해했으나, **타일엔티티 간의 상호작용**에 대해서는 생각을 해 본 적이 없습니다. 어떻게 하면 서로 다른 타입의 타일엔티티들 사이에 상호작용이 가능한 공통적인 시스템을 만들어낼 수 있을까요? 그냥 **인터페이스**를 갖다 박으면 되죠! 사용하기 쉽고, 명료하고, 아마 여러분들 머릿속에서 가장 먼저 떠오르는 아이디어였을 것입니다. 바로 이렇게요!
```java
public class MyTileEntity extends TileEntity implements IMyAwesomeMagic {

    // ...

    @Override
    public void doMyAwesomeMagic(){
        // ...
    }

    // ...

}
```
그리고 사용할 때에는...
```java
TileEntity te = world.getTileEntity(pos);
if(te instanceof IMyAwesomeMagic){
    IMyAwesomeMagic myAwesomeMagic = (IMyAwesomeMagic)te;
    myAwesomeMagic.doMyAwesomeMagic();
}
```
참 쉽죠?

하지만 이런 디자인은 얼마 못 가 여러분의 발목을 잡게 됩니다. 타일엔티티가 구현해야 되는 인터페이스의 수는 타일엔티티가 지원하고자 하는 기능의 갯수에 비례해 늘어나기 때문에, 곧 여러분은 다음과 같이 시작하는 2,000줄의 타일엔티티 코드가 눈 앞에 있는 것을 알아차리게 됩니다.
```java
public class MyTileEntity extends TileEntity
           implements IMyAwesomeMagic
                IEnergyStorage,
                IItemHandler,
                IFluidHandler,
                ISomeFeatureHandler,
                ISomeAnotherFeatureHandler {

    // 그리고... 끔찍한 메소드 덩어리.
```

타일엔티티마다 새로운 구현을 작성해야 하는 점도 문제를 야기합니다. 그야, 타일엔티티 코드의 80%를 이미 다른 곳에서 백만 번씩 쓰였던 코드로 채우게 되니까요. 이렇게 복사+붙여넣기한 코드는 내용이 완전히 같음에도 불구하고 재사용할 수 없게 됩니다. 게다가, 이 코드에 버그픽스 혹은 수정을 적용시켜야 한다면? 상상하기도 싫군요.

모든 문제를 해결시켜 주지는 않지만, 구조적인 하자를 약간이나마 줄일 수 있는 방법이 있습니다. [Delegate](https://en.wikipedia.org/wiki/Delegation_(object-oriented_programming))의 사용입니다. 쉽게 말하자면, 모든 인터페이스의 메소드 콜을 기능이 이미 구현된 인스턴스에 맡기는 거죠.
```java
public class MyTileEntity extends TileEntity implements IMyAwesomeMagic {
    private final IMyAwesomeMagic myAwesomeMagicDelegate = <기능 구현>;

    // ...

    @Override
    public void doMyAwesomeMagic(){
        myAwesomeMagicDelegate.doMyAwesomeMagic(); // Delegate 인스턴스로 콜 넘기기
    }

    // ...
}
```
이렇게 되면 우리 타일엔티티가 구현하는 인터페이스와 메소드 갯수가 줄지는 않았어도, 적어도 코드의 재사용은 가능해졌습니다.

여기서 더 멀리 가 봅시다. 만약 이 Delegate 인스턴스를 그냥 넘겨주어 사용할 수 있게 만든다면? 예를 들어, 이런 식으로요.
```java
public class MyTileEntity extends TileEntity implememts IMyAwesomeMagicProvider {
    private final IMyAwesomeMagic myAwesomeMagic = <기능 구현>;

    @Override
    public IMyAwesomeMagic getMyAwesomeMagic() {
        return myAwesomeMagic;
    }

    // ...
}
```
타일엔티티에 필요한 메소드는 단 한 개 뿐이군요! 이 코드는 다음과 같이 사용될 것입니다.
```java
TileEntity te = world.getTileEntity(pos);
if(te instanceof IMyAwesomeMagicProvider){
    IMyAwesomeMagic myAwesomeMagic = ((IMyAwesomeMagicProvider)te).getMyAwesomeMagic();
    myAwesomeMagic.doMyAwesomeMagic();
}
```
따라서, 위의 끔찍한 메소드 덩어리는 다음과 같은 "조금 더 볼만한" 덩어리로 축약될 수 있습니다.
```java
public class MyTileEntity extends TileEntity
           implements IMyAwesomeMagicProvider
                IEnergyStorageProvider,
                IItemHandlerProvider,
                IFluidHandlerProvider,
                ISomeFeatureHandlerProvider,
                ISomeAnotherFeatureHandlerProvider {
    private final IMyAwesomeMagic myAwesomeMagic = /* ... */;
    private final IEnergyStorage energyStorage = /* ... */;
    private final IItemHandler itemHandler = /* ... */;
    private final IFluidHandler fluidHandler = /* ... */;
    private final ISomeFeatureHandler someFeature = /* ... */;
    private final ISomeAnotherFeatureHandler someAnotherFeature = /* ... */;

    @Override
    public IMyAwesomeMagic getMyAwesomeMagic() {
        return myAwesomeMagic;
    }

    @Override
    public IEnergyStorage getEnergyStorage() {
        return energyStorage;
    }

    @Override
    public IItemHandler getItemHandler() {
        return itemHandler;
    }

    @Override
    public IFluidHandler getFluidHandler() {
        return fluidHandler;
    }

    @Override
    public ISomeFeatureHandler getSomeFeature() {
        return someFeature;
    }

    @Override
    public ISomeAnotherFeatureHandler getSomeAnotherFeature() {
        return someAnotherFeature;
    }
```
그런데... 과연 여기서 이 모든 `Provider`들의 의미가 있을까요? 물론, Provider들이 없으면 delegate를 받아올 수 있는 통일된 방법이 사라집니다만, 이 모든 Provider들이 각각 다른 타입의 고유한 인스턴스를 반환한다는 점을 생각해보면, 모든 타입마다 Provider를 만들지는 않아도 됩니다. 대신 키 값을, 예를 들어 `Class`를 받아서, 해당 값에 해당하는 인스턴스를 넘겨줄 수도 있습니다. 이런 식으로요.
```java
public class MyTileEntity extends TileEntity implements IContentProvider {
    private final IMyAwesomeMagic myAwesomeMagic = /* ... */;
    private final IEnergyStorage energyStorage = /* ... */;
    private final IItemHandler itemHandler = /* ... */;
    private final IFluidHandler fluidHandler = /* ... */;
    private final ISomeFeatureHandler someFeature = /* ... */;
    private final ISomeAnotherFeatureHandler someAnotherFeature = /* ... */;

    @Override
    @Nullable // 이 타일엔티티에 존재하지 않는 기능의 요청에는 아무 것도 반환해서는 안 되기에, getContent 메소드는 null을 반환할 수 있어야 합니다.
    public <T> T getContent(Class<T> classOfContent){
        if(classOfContent==IMyAwesomeMagic.class) return (T)myAwesomeMagic;
        else if(classOfContent==IEnergyStorage.class) return (T)energyStorage;
        else if(classOfContent==IItemHandler.class) return (T)itemHandler;
        else if(classOfContent==IFluidHandler.class) return (T)fluidHandler;
        else if(classOfContent==ISomeFeatureHandler.class) return (T)someFeature;
        else if(classOfContent==ISomeAnotherFeatureHandler.class) return (T)someAnotherFeature;
        else return null;
    }
}
```
**이거 보세요!** 우리는 **인터페이스 단 한 개**와 **메소드 단 한 개**로 모든 기능을 핸들링했으며, 코드는 가독성 있고 재사용과 유지보수에도 아무런 문제가 없습니다. 이러한 형태의 타일엔티티는 다음과 같이 사용되겠죠.
```java
TileEntity te = world.getTileEntity(pos);
if(te instanceof IContentProvider){
    IMyAwesomeMagic myAwesomeMagic = ((IContentProvider)te).getContent(IMyAwesomeMagic.class);
    if(myAwesomeMagic!=null){
        myAwesomeMagic.doMyAwesomeMagic();
    }
}
```
하지만 슬프게도, 우리의 `IContentProvider` 디자인에는 치명적인 단점이 있습니다. `IContentProvider`는 모든 모드가 사용 가능한 보편적인 라이브러리에 포함되어 있어야 하며, 그렇지 않을 경우에는 다른 모드들이 추가하는 기능은 이 구조를 사용할 수 없습니다.

흠, 만약 모든 모드들이 공유하는 라이브러리 중 `IContentProvider`와 같은 기능을 제공하는 라이브러리가 존재한다면...

...잠깐, 우리 무슨 얘기 중이었죠?

# Capability의 기본 구조
알고 보니 포지에서 기본으로 제공하는 `Capability` 시스템이 우리가 원하던 바로 그것이었습니다! 물론 완전 그대로는 아니며, 여러 케이스에서 가장 적절하게 사용될 수 있도록 여러 부분이 확장되고 조정되어 있습니다.

우리의 시스템에서 `IContentProvider`가 담당했던 역할을 처리하는 인터페이스는 `ICapabilityProvider`입니다. ICapabilityProvider는 타일엔티티를 제외한 여러 인게임 인스턴스에서 공통적으로 사용되며, 이를 상속하는 오브젝트들에는 어떤 Capability라도 원하는 대로 붙여서 똑같은 방법으로 사용할 수 있습니다. `ICapabilityProvider`를 기본적으로 구현하는 타입들은 다음과 같습니다.
* World
* TileEntity
* ItemStack
* Entity
* Chunk

보시다시피 TileEntity는 `ICapabilityProvider`를 기본으로 구현하기에, 사용 시 `ICapabilityProvider`로 형변환하지 않아도 됩니다.
```java
// ICapabilityProvider로의 형변환 없음!
IMyAwesomeMagic myAwesomeMagic = te.getCapability(MY_AWESOME_MAGIC).orElse(null);
```

`ICapabilityProvider`는 한 개의 추상 메소드와 한 개의 default 메소드를 포함합니다.
```java
public interface ICapabilityProvider{
    <T> LazyOptional<T> getCapability(Capability<T> cap, @Nullable Direction side);

    default <T> LazyOptional<T> getCapability(Capability<T> cap) {
        return getCapability(cap, null);
    }
} // 가독성을 위해 @Nonnull과 final은 제거되었습니다.
```
우리 시스템에서의 기능 요청은 `Class` 자체를 키 값으로 주어 핸들링했다면, Capability는 `Capability` 인스턴스를 키 값으로 사용합니다. 또한 ICapabilityProvider는 추가로 `Direction`을 받는데, 이는 블럭의 면 중 어떤 부분에 해당하는 Capability가 요청되었는지를 나타냅니다. 특정 방향에서의 요청에만 응답하는 것으로 특정 면에서만 접근 가능한 인벤토리를 만들거나, 특정 면에서만 전기를 빼낼 수 있게 하는 등의 섬세한 작업이 가능합니다. 이 방향은 `null`값으로 비워 둘 수 있으며, 방향이 없는 Capability 요청은 내부 혹은 자신에서의 요청을 나타냅니다.

또한 반환되는 인스턴스가 바로 지급되는 것이 아니라, `LazyOptional`이라는 인스턴스를 통해 반환됩니다. `LazyOptional`은 이름에서 알 수 있다시피 [실제 값의 요청 시 인스턴스가 생성되는(Lazy)](https://en.wikipedia.org/wiki/Lazy_evaluation) [존재할 수도 있고 없을 수도 있는 값(Optional)](https://en.wikipedia.org/wiki/Nullable_type)입니다. 하지만 이 클래스는 간단한 이름과는 다르게 상당히 비직관적인 구조와 쓰임새를 가지며, 추후에 더 자세히 설명됩니다.

`Capability`는 특정 타입의 기능에 대한 키 값입니다. Capability는 다음과 같이 선언될 수 있습니다.
```java
@CapabilityInject(IMyAwesomeMagic.class)
public static Capability<IMyAwesomeMagic> MY_AWESOME_MAGIC;
```
...잠깐, 값을 지정하지 않았으니 `null`이잖아요? 저 이상한 어노테이션은 뭔가요? 기다려 보세요. 차근차근 설명드릴게요.

Capability는 필드로 선언되더라도 실제 인스턴스의 등록 없이는 `null`의 상태를 유지합니다. Capability 인스턴스의 등록은 `FMLCommonSetupEvent`에서 진행할 수 있습니다.
```java
@SubscribeEvent
public static void setup(FMLCommonSetupEvent event){
    CapabilityManager.INSTANCE.register(IMyAwesomeMagic.class, new Capability.IStorage<IMyAwesomeMagic>(){
        @Nullable @Override public INBT writeNBT(Capability<IMyAwesomeMagic> capability, HotThing instance, Direction side){
            return null;
        }
        @Override public void readNBT(Capability<IMyAwesomeMagic> capability, IMyAwesomeMagic instance, Direction side, INBT nbt){}
    }, MySimpleAwesomeMagic::new);
}
```
`CapabilityManager.INSTANCE.register` 메소드는 3개의 인자를 받습니다.
1. 첫 번째는 Capability가 가지는 클래스 타입입니다. Capability가 등록될 때, 포지는 전달된 클래스 타입의 `CapabilityInject`를 가진 모든 선언된 Capability 필드에 인스턴스를 주입해 줍니다. 즉 위 예제에서는 `CapabilityManager.INSTANCE.register`가 실행되는 즉시 앞에서 선언한 `MY_AWESOME_MAGIC` 필드는 자동으로 Capabillity 인스턴스를 전달받게 됩니다. 이는 선언된 필드를 가진 클래스의 존재 여부와 상관없이 작동됩니다. 어떻게요? 마법*으로!

   이 클래스는 어떤 것이든 넣을 수 있습니다. 여러분의 클래스가 아니어도 됩니다. 여러분이 원한다면 `Integer` 타입의 Capability를 등록할 수도 있습니다... 추천드리지는 않습니다만. 하지만 이미 Capability가 등록된 클래스의 Capability를 다시 등록하지는 마세요!

   이 말은 즉, Capability의 생성에 사용된 Class의 상속 관계는 Capability를 구분하는 것 외엔 별 역할을 하지 않는다는 뜻도 됩니다. `List` 타입의 Capability와 `ArrayList` 타입의 두 Capability는 사용된 클래스가 서로 상속 관계에 있지만, Capability는 서로 같지 않습니다. 따라서 `List`에 해당하는 기능을 제공하는 `ICapabilityProvider`는 `ArrayList` 타입의 Capability로는 접근될 수 없을 수도 있습니다... 제공하는 기능의 타입이 `ArrayList`일지라도요.
2. 두 번째는 Capability의 NBT에서 읽어오는/NBT로 쓰는 기본 로직을 제공하는 `Capability.IStorage`입니다. 이 로직은 지정하지 않을 수 있으며, 간단하게 `writeNBT`에서는 `null`을 반환할 수 있습니다.
3. 마지막은 Capability에 해당하는 기능 중 가장 보편적인 것들을 제공하는 기본 구현 인스턴스를 제공하는 Factory입니다.
   
   저는 개인적으로 Capability의 이 부분은 사용해 본 적이 없습니다. 여러분의 기능을 하나의 ""보편적 기본 구현""에 얽매이게 만드는 것 자체부터 의문점을 가져 볼 만 한 부분입니다. 그래서 저는 팩토리의 호출에 다음과 같이 오류를 일으키도록 만듭니다.
   ```java
   () -> { throw new UnsupportedOperationException(); }
   ```
   구현하지 않아도 된다는 특별한 언급은 없지만, 어차피 이 녀석을 사용하는 사람은 아무도 없기 때문에 이런 식으로 구현해도 별 탈 없습니다._[[citation needed](#)]_

사실 저도 두 번째와 세 번째 패러미터가 존재하는 이유는 잘 모릅니다. 제가 알기로는 아무도 이 기능을 사용하지 않으니, 특별한 이유가 없으면 사용하지 않아도 될 것입니다. 여러분에게 중요한 부분은 Capability는 선언 이후에도 등록이 필요하며, 이는 `CapabilityManager.INSTANCE.register`를 통해 이루어진다는 점입니다.

그리고 잊어버리기 쉬운 점 중에서 등록이 이루어지기 전에는 선언된 Capability는 `null`이라는 점입니다. 만약 등록이 이루어지지 않았다면, 선언된 Capability는 

# TileEntity에서의 Capability 구현
대충 `Capability`의 등록 방법을 알아봤으니, Capability를 이용한 TileEntity를 제작하고 이를 이용해 봅시다. 아주 간단한 요약본은 다음과 같이 정의될 수 있습니다.
```java
public class MyTileEntity extends TileEntity {
    private final IMyAwesomeMagic myAwesomeMagic = /* ... */;

    private final LazyOptional<IMyAwesomeMagic> myAwesomeMagicCap = LazyOptional.of(() -> myAwesomeMagic);

    @Override
    public <T> LazyOptional<T> getCapability(Capability<T> cap, @Nullable Direction side){
        if(cap==ModCapabilities.MY_AWESOME_MAGIC){
            // cast()는 임의 타입의 LazyOptional을 LazyOptional<T>로 강제 캐스팅하는 메소드입니다.
            // 아래 방법과 같이 형변환을 수행할 수도 있습니다만, 이는 컴파일 단계에서 경고를 일으키게 됩니다.
            //   return (LazyOptional<T>)myAwesomeMagicCap;
            // 물론 cast()가 안전하다는 소리는 절대 아닙니다. 만약 엉뚱한 타입의 Capability에 반응하여 cast()를 사용하였다면, LazyOptional이 접근되는 즉시 ClassCastException을 일으킬 것입니다. 이 상황과 같이 정확히 무슨 타입이 목적인지 알고 있을 때에만 사용하세요.
            return myAwesomeMagicCap.cast(); 
        }
        return super.getCapability(cap, side);
    }
}
```
TileEntity 내부에 Capability가 존재하지 않을 시 super 메소드로 콜을 넘기는 부분에 주목하세요. 왜냐하면 비록 `TileEntity` 클래스 자체에서는 아무런 Capability를 자체적으로 제공하지는 않지만, 포지는 이벤트를 통해 TileEntity에 원하는 Capability를 부착할 수 있게 하는 기능을 제공합니다. 따라서 super 메소드를 호출해서 이벤트를 통해 추가된 Capability 또한 체크되도록 해야 합니다.

만약 특정 방향에만 반응하고 싶으시다면, 예를 들어 위 또는 아래에서의 접근에만 Capability를 반환하고 싶다면, 간단하게 다음과 같이 메소드를 확장하면 됩니다.
```java
@Override
public <T> LazyOptional<T> getCapability(Capability<T> cap, @Nullable Direction side){
    if(cap==ModCapabilities.MY_AWESOME_MAGIC){
        if(side==null||side==Direction.UP||side==Direction.DOWN) return myAwesomeMagicCap.cast();
        else return LazyOptional.empty(); // "기능 없음"은 null이 아니라 LazyOptinal.empty()입니다!
    }
    return super.getCapability(cap, side);
}
```
side는 `null`일 수 있다는 점 기억하세요. `null`을 switch문 등에 사용하게 되면 게임이 터집니다.

만약 우리가 원하는 기능이 read/write를 요구하지 않고, 다른 어떠한 내부 상호작용 또한 요구하지 않는다면, 우리에게 필요한 코드는 다음으로 충분합니다.
```java
public class MyTileEntity extends TileEntity {
    private final LazyOptional<IMyAwesomeMagic> myAwesomeMagic = LazyOptional.of(MySimpleAwesomeMagic::new);

    @Override
    public <T> LazyOptional<T> getCapability(Capability<T> cap, @Nullable Direction side){
        if(cap==ModCapabilities.MY_AWESOME_MAGIC){
            return myAwesomeMagic.cast();
        }
        return super.getCapability(cap, side);
    }
}
```
`LazyOptional`의 생성 시 받은 Supplier는 첫 번째 값 요청 시 단 한 번 호출되며, 이후 LazyOptional은 인스턴스가 지워질 때까지 해당 값을 유지합니다.

이와 여러분의 기능이 NBT로 저장되고 로드되어야 한다면, 당연히 이는 따로 핸들링되어야 합니다.
```java
public class MyTileEntity extends TileEntity {
    private final IMyAwesomeMagic myAwesomeMagic = /* ... */;

    private final LazyOptional<IMyAwesomeMagic> myAwesomeMagicCap = LazyOptional.of(() -> myAwesomeMagic);

    @Override
    public <T> LazyOptional<T> getCapability(Capability<T> cap, @Nullable Direction side){
        if(cap==ModCapabilities.MY_AWESOME_MAGIC){
            return myAwesomeMagic.cast();
        }
        return super.getCapability(cap, side);
    }

    @Override
    public void read(BlockState state, CompoundNBT nbt){
        super.read(state, nbt);
        myAwesomeMagic.read(nbt);
    }

    @Override
    public CompoundNBT write(CompoundNBT nbt){
        super.write(nbt);
        myAwesomeMagic.write(nbt);
        return nbt;
    }
}
```
여기서 가장 중요한 점은 `myAwesomeMagic` **필드는 final이며, 레퍼런스가 절대 변하지 않는다**는 점입니다. 기억하세요! `LazyOptional`의 값은 **단 한 번** evaluate됩니다. Capability로 제공하는 인스턴스를 변경하기 위해서는 상호작용을 부숴먹지 않기 위해 특별한 처리를 해야 하며, 이는 LazyOptional의 고급 사용법에서 설명합니다. 하지만 여전히 LazyOptional 인스턴스를 바꾸는 것은 굉장히 귀찮은 절차를 요구하기에, 가능한 한 권장되지 않는 구조입니다.

# Capability의 사용
구현된 TileEntity의 `LazyOptional`은 `getCapability` 호출로 가져올 수 있습니다.
```java
TileEntity te = world.getTileEntity(pos);
if(te!=null){
    LazyOptional<IMyAwesomeMagic> optional = te.getCapability(ModCapabilities.MY_AWESOME_MAGIC, side);
}
```
`LazyOptional`을 사용하는 방법은 몇 가지가 있습니다. 먼저 가장 간단한 케이스를 살펴봅시다 - Capability에 해당하는 값의 존재 여부만 체크할 때.
```java
if(optional.isPresent()){
    // Do the thing
}
```
`isPresent`는 `empty`가 아니며 무효화Invalidate되지 않은 LazyOptional일 경우 true를 반환합니다. 무효화가 뭐냐고요? 곧 알려드립니다!

위 메소드는 간단한 체크에는 유용하지만, 인스턴스를 필요로 하는 상황에서는 별 쓸모가 없습니다. 다음 사용법은 인스턴스를 가져와 체크하며, 보편적으로 사용 가능합니다.
```java
IMyAwesomeMagic magic = optional.orElse(null);
if(magic!=null) {
    // Do the thing
}
```
`orElse`는 값이 존재하지 않는 경우 인자로 전달받은 기본값을 대신 반환합니다.

추가로, 기본값은 굳이 null이 아니어도 됩니다.
```java
IMyAwesomeMagic magic = optional.orElse(DEFAULT_MAGIC);
// Do the thing - no null checks!
```
`optional.orElse(null)` 후 null 체크가 거슬린다면 `ifPresent`를 사용할 수도 있습니다. 람다식 내부의 문장은 값의 존재 시에만 실행됩니다.
```java
optional.ifPresent(magic -> {
    // Do the thing
});
```
또는, 기본값을 제공하고는 싶지만 값이 존재하지 않을 때만 기본값의 Evaluate를 실행하고 싶을 때도 있을 것입니다. 그럴 때는 대신 기본값의 Supplier를 인자로 받는 `orElseGet`을 사용하시면 됩니다.
```java
IMyAwesomeMagic magic = optional.orElseGet(SomeDefaultMagicManager::createDefaultMagic);
// Do the thing
```
마지막으로, 만약 Capability가 존재하지 않을 때 오류를 일으키고 싶다면, 다음 메소드를 사용하시면 됩니다.
```java
Juliet juliet = optional.orElseThrow(() -> new RomeoDiedException("Juliet is dead"));
// Do the... "thing"
```
LazyOptional은 편의를 위한 메소드를 몇 가지 추가로 제공합니다. 하지만 이 정도만 알아도 여러분이 원하는 것을 만들기에는 충분할 것입니다.

다음으로 넘어가기 전에, `isPresent`를 제외한 **모든** 메소드는 `LazyOptional`의 내부 값을 evalute시킨다는 점은 알아두세요.

# LazyOptional의 고급 사용법
`LazyOptional`은 개념적으로 복잡하지 않지만, 여러 상황에서 그다지 직관적이지 않은 부분을 가지고 있습니다. 이것들을 모르고 지나친다면 잘못된 코드를 짤 가능성이 높습니다.

첫 번째로 중요한 `LazyOptional`의 특성 중 하나는 **재사용 가능**하다는 점입니다. `LazyOptional`은 다른 TileEntity와 같은 객체의 내부에 캐시될 수 있으며, 캐시된 `LazyOptional`은 특수한 인풋 이전까지는 Capability에 대한 유효한 값을 제공해야 합니다. 다음 예제를 봅시다.
```java
public class AnotherTileEntity extends TileEntity implements ITickableTileEntity{
    private LazyOptional<IMyAwesomeMagic> adjacentMagic = LazyOptional.empty();

    @Override
    public void tick() {
        if(world.isRemote) return;
        IMyAwesomeMagic magic = adjacentMagic.orElse(null);
        if(magic!=null) {
            // Do the thing
        }
    }

    public void refreshAdjacentMagic(){
        TileEntity te = world.getTileEntity(pos.offset(Direction.UP));
        if(te!=null) {
            adjacentMagic  = te.getCapability(ModCapabilities.MY_AWESOME_MAGIC);
        }else adjacentMagic = LazyOptional.empty();
    }
}
```
Capability를 사용하는 모습이 보이는군요... 하지만 이 코드는 뭔가 다릅니다. 이 TileEntity는 Capability를 제공하지 않습니다. 대신, 이 TileEntity는 자신의 바로 위 블럭에 있는 Capability를 사용합니다. 그리고 이 과정에서 전달받은 `LazyOptional`을 내부에 저장하는 모습을 볼 수 있습니다. 이는 매 틱마다, 또는 매 접근마다 TileEntity에 접근하여 Capability를 뜯어오는 번거로운 과정을 생략할 수 있도록 합니다.

하지만 이 구조가 완벽한 것은 아닙니다. 만약 받아온 `LazyOptional`이 공급원 TileEntity가 월드에서 사라지거나 하는 이유로 무효화되었다면, `adjacentMagic` 필드는 잘못된 값으로의 추가적인 접근을 막기 위해 `LazyOptional.empty()`로 초기화되어야 합니다. 어떻게 해야 할까요? 한정된 상황에서라면 단순히 블럭의 변화를 체크할 수도 있겠습니다만, 만약 공급원 TileEntity의 내부에서 Capability로 반환한 `LazyOptional`을 초기화하고 새 값을 반환해야만 한다면? `ICapabilityProvider`는 TileEntity뿐만이 아니며, Capability의 사용처 또한 TileEntity에 한정된 것이 아닙니다. `LazyOptional`의 수명을 관리하고 이를 통보해야 하는 상황은 생각보다 흔합니다.

다행히도, `LazyOptional`은 자체적으로 이러한 상황을 해결할 수 있도록 `invalidate` 메소드를 제공합니다.
```java
myLazyOptional.invalidate();
```
`invalidate`가 호출된 `LazyOptional`은 그 기능을 **영구적으로** 잃습니다. LazyOptional의 값은 더 이상 접근될 수 없으며, `isPresent` 체크는 `false`를 반환합니다.

또한 `invalidate`가 호출될 때 `LazyOptional`은 이벤트를 생성합니다. 아뇨, 포지 이벤트 말고요! 이 이벤트는 `LazyOptional` 내부에서 작동하는 콜백입니다.
```java
myLazyOptional.addListener(lazyOptional -> {
    // 이 코드는 `myLazyOptional.invalidate();` 내부에서 호출됩니다.
});
```
