이 작은 튜토리얼 안에서는 Capability의 기초와 더불어 TileEntity 안에서의 Capability의 구현, 그리고 그의 사용에 대해 다룹니다. 모드 간 상호작용을 다루는 작은 섹션 또한 존재합니다.
기준 버전은 1.16입니다. 하지만 적어도 Capability에 대한 부분은 1.13까지 적용 가능하며, 1.12 이하 또한 `LazyOptional`을 제외하면 참고 가능합니다.

## 목차
1. [**Capability의 필요성**](Capability의-필요성)
2. [**Capability의 기본 구조**](Capability의-기본-구조)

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
