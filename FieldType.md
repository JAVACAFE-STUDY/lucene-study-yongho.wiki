* 패키지 : org.apache.lucene.document.FieldType
* 구현한 인터페이스 : IndexableFieldType

FieldType은 하나의 Field를 위한 속성들로 구성된다.

## Methods

### checkIfFrozen

```java
protected void checkIfFrozen()
```

* FieldType의 freeze 필드가 true인 경우에는 예외를 발생시킨다.

### freeze

```java
public void freeze()
```

* 변경되는 것을 방지한다. 
* 의도치 않은 변경을 방지하기 위해 FieldType의 속성들이 설정되면 이 메소드를 호출해주는 것을 권장한다.

### stored

```java
public boolean stored()
```

* 이 필드의 값이 true인 경우 저장되어야 한다. 
* 기본값은 false.
* IndexableFieldType 인터페이스의 메소드를 구현한 것이다.

### setStored

```java
public void setStored(boolean value)
```

* 이 필드를 저장하려면 true로 설정한다.
* 설정 시도 시 frozen 값이 true로 되어 있는 경우 IllegalStateException 발생.

### tokenized

```java
public boolean tokenized()
```

* 이 필드의 값이 Analyzer에 의해 분석되어야 한다면 true가 반환된다.
* IndexableFieldType.indexOptions()가 IndexOptions.NONE을 반환하는 경우 이 메소드는 효력이 없다.
* 기본값은 true.
* IndexableFieldType 인터페이스의 메소드를 구현한 것이다.
* 연관 메소드:
  * setTokenized(boolean)

### setTokenized

```java
public void setTokenized(boolean value)
```

* 설정된 Analyzer에 의해 이 필드의 컨텐츠들이 tokenize 되도록 하려면 인자로 true를 전달한다.
* 설정 시도 시 frozen 값이 true로 되어 있는 경우 IllegalStateException 발생.
* 연관 메소드
  * tokenized()

### storeTermVectors

```java
public boolean storeTermVectors()
```

* 이 필드의 색인된 form을 term vector에 저장하는 경우 true를 반환한다.
* `IndexReader.getTermVector (int, String)`로부터 문서 지향의 방법(document-oriented)으로 액세스 할 수 있는 축소 된 형태의 역파일 색인이 구축된다.
* 이 옵션은 IndexableFieldType.indexOptions()의 반환값이 IndexOptions.NONE인 경우 사용할 수 없다.
* 기본 값은 false
* IndexableFieldType 인터페이스의 메소드를 구현한 것이다.
* 연관 메소드
  * setStoreTermVectors(boolean)

### setStoreTermVectors

```java
public void setStoreTermVectors(boolean value)
```

* 이 필드의 색인된 form을 term vector에 저장하려면 true로 설정한다.
* 설정 시도 시 frozen 값이 true로 되어 있는 경우 IllegalStateException 발생.
* 연관 메소드
  * storeTermVectors()

### storeTermVectorOffsets

```java
public boolean storeTermVectorOffsets()
```

* 이 필드의 token character offset을 term vector에 저장하는 경우 true를 반환한다.
* 이 옵션은 term vector가 활성화되어 있지 않은 경우(`IndexableFieldType.storeTermVectors()`가 false인 경우) 사용할 수 없다.
* 기본값은 false.
* IndexableFieldType 인터페이스의 메소드를 구현한 것이다.
* 연관 메소드
  * setStoreTermVectorOffsets(boolean)

### setStoreTermVectorOffsets

```java
public void setStoreTermVectorOffsets(boolean value)
```

* 이 필드의 token character offset을 term vector에 저장하려면 true로 설정한다.
* 설정 시도 시 frozen 값이 true로 되어 있는 경우 IllegalStateException 발생.
* 연관 메소드
  * storeTermVectorOffsets()

### storeTermVectorPositions

```java
public boolean storeTermVectorPositions()
```

* 이 필드의 token position을 term vector에 저장하는 경우 true를 반환한다.
* 이 옵션은 term vector가 활성화되어 있지 않은 경우(`IndexableFieldType.storeTermVectors()`가 false인 경우) 사용할 수 없다.
* 기본값은 false.
* IndexableFieldType 인터페이스의 메소드를 구현한 것이다.
* 연관 메소드
  * setStoreTermVectorPositions(boolean)

### setStoreTermVectorPositions

```java
public void setStoreTermVectorPositions(boolean value)
```

* 이 필드의 token position을 term vector에 저장하려면 true로 설정한다.
* 설정 시도 시 frozen 값이 true로 되어 있는 경우 IllegalStateException 발생.
* 연관 메소드
  * storeTermVectorPositions()

### storeTermVectorPayloads

```java
public boolean storeTermVectorPayloads()
```

* 이 필드의 token payload를 term vector에 저장하는 경우 true를 반환한다.
* 이 옵션은 term vector가 활성화되어 있지 않은 경우(`IndexableFieldType.storeTermVectors()`가 false인 경우) 사용할 수 없다.
* 기본값은 false
* IndexableFieldType 인터페이스의 메소드를 구현한 것이다.
* 연관 메소드
  * setStoreTermVectorPayloads(boolean)

### setStoreTermVectorPayloads

```java
public void setStoreTermVectorPayloads(boolean value)
```

* 이 필드의 token payload를 term vector에 저장하려면 true로 설정한다.
* 설정 시도 시 frozen 값이 true로 되어 있는 경우 IllegalStateException 발생.
* 연관 메소드
  * storeTermVectorPayloads()

### omitNorms

```java
public boolean omitNorms()
```


## 참고

* [루씬 4.10.3 API FieldType](https://lucene.apache.org/core/4_10_3/core/org/apache/lucene/document/FieldType.html)