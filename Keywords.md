## Nightly build

Nightly build는 자동으로 수행되는 중립(neutral) 빌드를 의미한다. 이는 일반적으로 아무도 사무실에서 일하지 않을 때 빌드를 수행하고 그 동안 소스 코드가 변경되는 일은 없다.(그래서 이름이 Nightly build 인 듯) 빌드 결과는 프로그래머에 의해 검사되며 일반적으로 소스 코드의 최근 변경 사항이 소프트웨어의 빌드 프로세스 또는 기능을 손상시키지 않았는지 확인하는 것을 우선으로 한다.

## IdentityHashMap<>

이 클래스는 키를 비교할 때 객체 동등성 대신 참조 동등성을 사용한다. 즉, 2개의 키 k1, k2가 있을 경우 `k1 == k2`가 true 인 경우에만 같다고 판정된다. hashMap과 같은 Map 구현에서는 `k1 == null? k2 == null : k1.equals (k2)`인 경우에만 같다고 판정된다.

## Thread Group

* 모든 스레드들은 반드시 스레드 그룹에 속하게 되는데 특별히 지정하지 않으면 main 스레드가 속한 스레드 그룹의 하위로 들어가게 된다. 
* 아래는 루씬의 Test Framework 수행 중 스레드 그룹의 속성들이다. parent가 main 스레드 인 것을 볼 수 있다.
```
threadGroup = {RunnerThreadGroup@1026} "com.carrotsearch.randomizedtesting.RunnerThreadGroup[name=TGRP-TestCheckIndex,maxpri=10]"
 parent = {ThreadGroup@1130} "java.lang.ThreadGroup[name=main,maxpri=10]"
 name = "TGRP-TestCheckIndex"
 maxPriority = 10
 destroyed = false
 daemon = false
 vmAllowSuspension = false
 nUnstartedThreads = 0
 nthreads = 2
 threads = {Thread[4]@1132} 
 ngroups = 0
 groups = null
```
  * 여기서 현재 스레드 그룹이 main이 아닌 이유는 루씬에서 test를 실행할 때 `RunnerThreadGroup`을 생성하여 main 스레드 그룹 하위의 스레드 그룹 생성 후 이후에 생성되는 스레드들은 이 스레드 그룹에 할당한다.
  ```java
  public final class RandomizedRunner extends Runner implements Filterable {
    ...
    this.runnerThreadGroup = new RunnerThreadGroup(
        "TGRP-" + Classes.simpleName(suiteClass));

    final Thread runner = new Thread(runnerThreadGroup,
        "SUITE-" + Classes.simpleName(suiteClass) + "-seed#" + SeedUtils.formatSeedChain(runnerRandomness)) {
      public void run() { ... }
    }
    ...
  }
  ```

## InfoStream

* 패키지 : org.apache.lucene.util.InfoStream
* IndexWriter와 같은 루씬 클래스들을 위한 디버깅 API
* message를 출력하기 위한 용도.
