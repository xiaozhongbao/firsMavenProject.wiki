

一 集合接口
1.集合的继承关系示意图
肖忠保 > JAVA集合框架学习 > image2016-10-22 21:54:58.png
Map并不属于Collection接口，它们的区别在于集合接口每个位置只放置一个元素（对象），而Map存放的是键值对。
2.感兴趣的方法
boolean add(E e);//研究下，Set接口添加时怎么判断元素是否重复
boolean remove(Object o);
boolean contains(Object o);
Iterator<E> iterator();
// iterator 删除元素时，当前元素被删，怎么得到下一个元素呢?删除方法由next方法返回的最后一个元素，在每次调用next时，remove方法只能被调用一次？
public void remove() {
    if (lastRet < 0)
        throw new IllegalStateException();
    checkForComodification();

    try {
        ArrayList.this.remove(lastRet);//当第二次调用删除的时候，lastRet这个值为-1，导致删除失败
        cursor = lastRet;//游标指示当前元素
        lastRet = -1;
        expectedModCount = modCount;
    } catch (IndexOutOfBoundsException ex) {
        throw new ConcurrentModificationException();
    }
}

二 常用集合接口
List接口
接口名	简述	实现	操作特性	成员要求


List

提供基于索引的
对成员进行随机访问
ArrayList	
如果要支持随机访问，而不必在除尾部的任何位置插入或除去元素，
是基于可变长的数组实现
Object对象及子类型
LinkList	
频繁的从列表的中间位置添加和除去元素
基于双向链表实现的
Object对象及子类型

Set
集合中的对象不按特定的方式排序
并且没有重复对象
HashSet	 按照哈希算法来存取集合中的对象，存取速度比较快	Object对象及子类型
TreeSet	实现了SortedSet接口，能够对集合中的对象进行排序	Object对象及子类型
List接口提供面向位置的操作包括插入某个元素或 Collection 的功能，还包括获取、除去或更改元素的功能;
在List中搜索元素可以从列表的头部或尾部开始，如果找到元素，还将报告元素所在的位置。
Set接口确保集合里元素的唯一性，它是怎么判断的呢？参考HashSet的实现
// Dummy value to associate with an Object in the backing Map
private static final Object PRESENT = new Object();
public boolean add(E e) {
    return map.put(e, PRESENT)==null;
}
巧妙运用Map里键不能重复的特性，而值在这里并没有什么意义，所以都统一存了个Object对象。
Set里面能存null值吗？参考Set的contains()方法，发现是可以存的。
public boolean contains(Object o) {
    Iterator<E> it = iterator();
    if (o==null) {
        while (it.hasNext())
            if (it.next()==null)//说明null可以存进来的
                return true;
    } else {
        while (it.hasNext())
            if (o.equals(it.next()))
                return true;
    }
    return false;
}

三 Map
1.Map里元素是怎么存放的
/**
 * An empty table instance to share when the table is not inflated.
 */
static final Entry<?,?>[] EMPTY_TABLE = {};

/**
 * The table, resized as necessary. Length MUST Always be a power of two.
 */
transient Entry<K,V>[] table = (Entry<K,V>[]) EMPTY_TABLE;


//内部类，跟链表很像，用来保存键值对以及hashCode，next用来保存hashCode相等的对象引用值，和链表的next功能一样
static class Entry<K,V> implements Map.Entry<K,V> {
    final K key;
    V value;
    Entry<K,V> next;
    int hash;

    /**
     * Creates new entry.
     */
    Entry(int h, K k, V v, Entry<K,V> n) {
        value = v;
        next = n;
        key = k;
        hash = h;
    }
//省略get、set和其他方法
//hashCode的计算方法，这个计算方法我也不是很明白，它怎么能最大限度的避免冲突
final int hash(Object k) {
    int h = hashSeed;
    if (0 != h && k instanceof String) {
        return sun.misc.Hashing.stringHash32((String) k);
    }

    h ^= k.hashCode();

    // This function ensures that hashCodes that differ only by
    // constant multiples at each bit position have a bounded
    // number of collisions (approximately 8 at default load factor).
    h ^= (h >>> 20) ^ (h >>> 12);
    return h ^ (h >>> 7) ^ (h >>> 4);
}
}
其实就是对象数组存储的键值对，这好像跟hash也扯不上关系，看一下它的put()方法
//前面的代码主要进行k值是否重复，如果重复则覆盖原有值
if ((size >= threshold) && (null != table[bucketIndex])) {
    resize(2 * table.length);//确保数组的长度是2的整数次幂
    hash = (null != key) ? hash(key) : 0;//说明null值被放在了第0个位置里
    bucketIndex = indexFor(hash, table.length);//h & (length-1)返回数组里的索引，hashcode的作用
}
//添加元素到map里
Entry<K,V> e = table[bucketIndex];//这个地方比较有意思，没有判断当前位置是否有元素，而是把当前位置的对象存副本，
table[bucketIndex] = new Entry<>(hash, key, value, e);//再把新对象添加到当前位置，把以前的对象链接到新加对象的后面，可以确定每个链的最后一个一定是null;
size++;
不能把Map作为一个键或值添加给自身？把键或值的组作为集合来处理 
四 equals()和hashcode()
1.重写equals()方法满足5个条件:
对称性：如果x.equals(y)返回是“true”，那么y.equals(x)也应该返回是“true”。 
反射性：x.equals(x)必须返回是“true”。 
类推性：如果x.equals(y)返回是“true”，而且y.equals(z)返回是“true”，那么z.equals(x)也应该返回是“true”。 
还有一致性：如果x.equals(y)返回是“true”，只要x和y内容一直不变，不管你重复x.equals(y)多少次，返回都是“true”。 
任何情况下，x.equals(null)，永远返回是“false”；x.equals(和x不同类型的对象)永远返回是“false”。 
@Override
public boolean  equals(Object o){
    if (this==o){
        return  true;
    }
    if (o instanceof Address){
        Address address=(Address) o;
//对与地址而言可能只关心国家、城市、街道以及街牌号就行；不用管楼层，所以重写equals方法可以只关心重要的域
        return  country.equals(address.country) && city.equals(address.city)
                && street.equals(address.street) && number.equals(address.number);
    }
    return false;
}

2.hashCode一般对象计算方法
@Override
public  int hashCode(){
    int hash=17;
    //31=2^5-1;31*i=2^5*i-i;把乘法转化成移位运算和减法操作
    hash=31*hash+country.hashCode();
    hash=31*hash+city.hashCode();
    hash=31*hash+street.hashCode();
    hash=31*hash+number.hashCode();
    return hash;
}
参加计算的域和equals()方法比较的域一般要求一样，给hash赋予一个非零值，则计算的散列值为0的域将受到影视；
如果给hash赋予一个初始值为0，则整个散列值将不受这些初始域的影响，因为这些初始域会增加冲突的可能性；
凡是参加equanls()方法计算的域都应该参加hashcode()的计算；
所以有equals()相等的两个对象，hashcode()一定相等； equals（）不相等的两个对象，却并不能证明他们的hashcode()不相等；
Object类中的hashcode()是一个本地方法，它是一个本地方法，比较的是对象的地址（引用地址）。
3.在java的集合中，判断两个对象是否相等的规则是： 
1)判断两个对象的hashCode是否相等 
      如果不相等，认为两个对象也不相等，完毕 
      如果相等，转入2) 
（这一点只是为了提高存储效率而要求的，其实理论上没有也可以，但如果没有，实际使用时效率会大大降低，所以我们这里将其做为必需的。后面会重点讲到这个问题。） 
2)判断两个对象用equals运算是否相等 
      如果不相等，认为两个对象也不相等 
      如果相等，认为两个对象相等（equals()是判断两个对象是否相等的关键） 
为什么是两条准则，难道用第一条不行吗？不行，因为前面已经说了，hashcode()相等时，equals()方法也可能不等，所以必须用第2条准则进行限制，才能保证加入的为非重复元素。
public V put(K key, V value) {
    if (table == EMPTY_TABLE) {
        inflateTable(threshold);
    }
//对key为null值进行处理
    if (key == null)
        return putForNullKey(value);
    int hash = hash(key);
    int i = indexFor(hash, table.length);
    for (Entry<K,V> e = table[i]; e != null; e = e.next) {
        Object k;
//判断键是否重复，首先计算hashcode,然后比较对象是否相等或者equals()方法是否相等
        if (e.hash == hash && ((k = e.key) == key || key.equals(k))) {
            V oldValue = e.value;
            e.value = value;
            e.recordAccess(this);
            return oldValue;
        }
    }

    modCount++;
    addEntry(hash, key, value, i);
    return null;
}

 
