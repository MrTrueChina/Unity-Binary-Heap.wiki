### 公开属性
```C#
Count
堆中元素总数
```
```C#
IsEmpty
这个二叉堆是不是空的
```

### 公开方法
```C#
public void Add(T obj)
向堆中添加对象
```
```C#
public bool All(Predicate<T> predicate)
检测堆中所有对象是否都符合指定标准
```
```C#
public bool Any(Predicate<T> predicate)
检测堆中是否有至少一个对象符合指定标准
```
```C#
public bool Contains(T obj)
检测堆中是否含有指定对象
```
```C#
public List<T> GetList()
获取对象列表，需要注意这个列表是乱序的
```
```C#
public T GetTop()
获取堆顶对象
```
```C#
public bool Remove(T obj)
移除第一个指定的对象
```
```C#
public void RemoveAll(Predicate<T> predicate)
移除所有符合指定标准的对象
```
```C#
public void UpdateAll()
更新堆中所有对象的排序
```
```C#
public void Update(Predicate<T> predicate)
更新堆中所有符合指定标准的对象的排序
```