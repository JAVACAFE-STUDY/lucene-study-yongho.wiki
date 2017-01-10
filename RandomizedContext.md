### current

* 호출한 현재 스레드의 인스턴스로 RandomizedContext를 생성하여 반환한다. 스레드의 scope를 벗어난 경우 IllegalStateException이 발생한다.
  * 현재 스레드를 `context(Thread) 메소드`의 인자로 전달.
