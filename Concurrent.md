# Concurrent

## Thread

Java는 Thread 클래스를 사용해 스레드를 다룰 수 있다.

두 가지 방법을 이용해 스레드를 생성할 수 있다.

1. Thread 클래스를 상속받아 run

```java
public class Main {
	public static void main(String[] args) {
		MyThread thread = new MyThread();
		thread.start();
	}
}

class MyThread extends Thread {
    public void run() {
        // 스레드가 실행할 작업 정의
    }
}
```

1. Runnable 인터페이스를 상속

```java
public class Main {
	public static void main(String[] args) {
		MyRunnable runnable = new MyRunnable();
		Thread thread = new Thread(runnable);
		thread.start();
	}
}

class MyRunnable implements Runnable {
    public void run() {
        // 스레드가 실행할 작업 정의
    }
}
```

Thread는 Runnable 인터페이스를 상속 받기 때문에 결국 스레드가 실행되는 방법은 같다.

이 방법은 개발자가 스레드를 직접 다루는 방법이다.

하지만 스레드는 실행 순서를 보장해주지 않기 때문에 여러 스레드가 복잡하게 얽히게 되면 스레드 간의 동기화, 기아와 같은 문제가 발생하게 된다.

concurrent 패키지를 사용하면 이런 문제를 해결할 수 있고 효율적인 스레드 관리가 가능하다.

JVM은 스레드의 생성과 실행을 담당하고, 스레드 관리는 OS의 스레드 스케줄러가 담당한다.

## Concurrent

동시성이라는 뜻이다.

주제와 살짝 다른 이야기이지만, 프로그래밍에서 동시성은 컨텍스트 스위칭을 통해 작업을 전환하면서 여러 작업이 동시에 수행되는 것처럼 보이는 것이다.

실제로 동시에 작업이 수행되는 것은 병렬성이라고 한다.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/142b2f92-db98-43b4-b810-54b1f4c76e74/Untitled.png)

Java의 concurrent 패키지는 동시성 프로그래밍과 멀티스레드 환경에서 사용되는 다양한 동시성 유틸리티를 제공한다. 이 패키지는 Java 5부터 도입되었으며, 스레드 관리, 동기화, 병렬 처리, 동시성 컬렉션 등을 위한 클래스와 인터페이스를 포함하고 있다.

concurrent 패키지의 주요 기능과 클래스에는 다음과 같은 것들이 있다:

1. 스레드 관리:
    - **`Executor`**: 작업을 비동기적으로 실행하는 인터페이스
    - **`ExecutorService`**: 작업의 제출과 실행을 관리하는 인터페이스로, 스레드 풀을 사용하여 작업을 관리
    - **`ThreadPoolExecutor`**: 커스터마이즈 가능한 스레드 풀 구현체
2. 동기화와 상호작용:
    - **`Lock`**: 락을 제공하는 인터페이스로, 명시적인 락 기능을 사용하여 스레드 간의 동기화를 수행
    - **`ReentrantLock`**: **`Lock`** 인터페이스의 구현체로, 재진입이 가능한 락을 제공
    - **`Semaphore`**: 특정 리소스에 대한 접근을 제한하는 동기화 기법을 제공
    - **`CountDownLatch`**: 특정 수의 작업이 완료될 때까지 대기하는 기능을 제공
    - **`CyclicBarrier`**: 스레드가 특정 지점에서 만나기를 기다리는 기능을 제공
3. 동시성 컬렉션:
    - **`ConcurrentHashMap`**: 스레드 안전한 해시 맵 구현체로, 동시적인 접근을 허용
    - **`ConcurrentLinkedQueue`**: 스레드 안전한 연결 리스트 기반 큐 구현체
4. 원자적 연산:
    - **`AtomicInteger`**, **`AtomicLong`**, **`AtomicReference`** 등: 스레드 안전한 원자적 연산을 제공하는 클래스

concurrent 패키지를 사용하면 위의 스레드 생성을 다음과 같이 바꿀 수 있다.

```java
public class Main {
	private static final int THREAD_POOL_COUNT = 10;
	public static void main(String[] args) {
		MyRunnable runnable = new MyRunnable();
		ExecutorService executor = Executors.newFixedThreadPool(THREAD_POOL_COUNT);
    executor.execute(new Thread());
    executor.shutdown();
	}
}
```

위 방식의 장점은 **`ExecutorService`**가 스레드를 관리해준다는 것이다.

위의 코드에서는 하나의 스레드만 생성했지만, 실제는 여러 개의 스레드가 생성되었다 종료되기를 반복할 것이다. 만약 스레드를 직접 생성하고 종료한다면 그에 따른 오버헤드가 발생한다.

 **`ExecutorService`**를 사용하면 스레드 풀을 이용해 스레드를 관리하기 때문에, 사용이 끝난 스레드는 제거하지 않고 스레드 풀에 반납하여 생성과 삭제 비용을 줄일 수 있다.

동시성 컬렉션을 이용하면 멀티 스레드 환경에서도 동기화된 자료구조를 사용할 수 있다.

```java
public V put(K key, V value) {
    return putVal(key, value, false);
}

/** Implementation for put and putIfAbsent */
final V putVal(K key, V value, boolean onlyIfAbsent) {
    if (key == null || value == null) throw new NullPointerException();
    int hash = spread(key.hashCode());
    int binCount = 0;
    for (Node<K,V>[] tab = table;;) {
        Node<K,V> f; int n, i, fh; K fk; V fv;
        if (tab == null || (n = tab.length) == 0)
            tab = initTable();
        else if ((f = tabAt(tab, i = (n - 1) & hash)) == null) {
            if (casTabAt(tab, i, null, new Node<K,V>(hash, key, value)))
                break;                   // no lock when adding to empty bin
        }
        else if ((fh = f.hash) == MOVED)
            tab = helpTransfer(tab, f);
        else if (onlyIfAbsent // check first node without acquiring lock
                 && fh == hash
                 && ((fk = f.key) == key || (fk != null && key.equals(fk)))
                 && (fv = f.val) != null)
            return fv;
        else {
            V oldVal = null;
            **synchronized** (f) {
                if (tabAt(tab, i) == f) {
                    ...
                }
            }
            if (binCount != 0) {
                if (binCount >= TREEIFY_THRESHOLD)
                    treeifyBin(tab, i);
                if (oldVal != null)
                    return oldVal;
                break;
            }
        }
    }
    addCount(1L, binCount);
    return null;
}
```

해당 코드는 ConcurrentHashMap의 put 메소드이다.

putVal()에 보면 synchronized 키워드를 쓴 것을 볼 수 있다. 이를 통해 해당 자료구조에 값을 입력할 때, 동기화를 사용한다는 것을 알 수 있다.