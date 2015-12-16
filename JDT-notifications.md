#### Open existing file <B>

```java
[main] DEBUG com.incquerylabs.evm.jdt.ui.JavaProjectHandler  - Java Model[*]: {CHILDREN}
	test[*]: {CHILDREN}
		src[*]: {CHILDREN}
			test[*]: {CHILDREN}
				[Working copy] B.java[*]: {PRIMARY WORKING COPY}
[org.eclipse.jdt.internal.ui.text.JavaReconciler] DEBUG com.incquerylabs.evm.jdt.ui.JavaProjectHandler  - [Working copy] B.java[*]: {AST AFFECTED}
```

#### Close unmodified file <B>

```java
[main] DEBUG com.incquerylabs.evm.jdt.ui.JavaProjectHandler  - Java Model[*]: {CHILDREN}
	test[*]: {CHILDREN}
		src[*]: {CHILDREN}
			test[*]: {CHILDREN}
				B.java[*]: {PRIMARY WORKING COPY}
```

#### Delete closed file <B>

```java
562541 [ModalContext] DEBUG com.incquerylabs.evm.jdt.ui.JavaProjectHandler  - Java Model[*]: {CHILDREN}
	test[*]: {CHILDREN}
		src[*]: {CHILDREN}
			test[*]: {CHILDREN}
				B.java[-]: {}
```