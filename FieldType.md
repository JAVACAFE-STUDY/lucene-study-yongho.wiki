* 패키지 : org.apache.lucene.document.FieldType
* 구현한 인터페이스 : IndexableFieldType

FieldType은 하나의 Field를 위한 속성들로 구성된다.

## Methods

### checkIfFrozen

```java
protected void checkIfFrozen()
```

FieldType의 freeze 필드가 true인 경우에는 예외를 발생시킨다. 서브 클래스는 setter 내에서 이것을 추가 상태로 호출해야합니다.

### freeze

```java
public void freeze()
```

변경되는 것을 방지한다. Note, 의도되지 않은 변경을 방지하기 위해 FieldType의 속성들이 설정되면 이 메소드를 호출해주는 것을 권장한다.

### stored

```java
public boolean stored()
```

이 필드의 값이 true인 경우 저장되어야 한다. 기본값은 falseTrue if the field's value should be stored
stored 메서드는 IndexableFieldType 인터페이스의 메소드를 구현한 것이다.


## 참고

* [루씬 4.10.3 API FieldType](https://lucene.apache.org/core/4_10_3/core/org/apache/lucene/document/FieldType.html)