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
