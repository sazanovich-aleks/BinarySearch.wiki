## Описание класса BinarySearch ##

```java
class BinarySearch{
    public int []arrKeys;
    public int size;

    public  BinarySearch(int size) {
        this.size = size;
        arrKeys = new int[size];
        this.generateValues();
        Arrays.sort(arrKeys);
    }
}
```
**arrKeys** - храним массив со значениями<br/>
**size** - размер с массивом<br/>
**Arrays.sort** - сортируем ключи по убыванию<br/>