This page collects the delta printouts from the Java Core notifications for different operations.

#### Open existing file *B*

```java
[main] DEBUG com.incquerylabs.evm.jdt.ui.JavaProjectHandler  - Java Model[*]: {CHILDREN}
	test[*]: {CHILDREN}
		src[*]: {CHILDREN}
			test[*]: {CHILDREN}
				[Working copy] B.java[*]: {PRIMARY WORKING COPY}
[org.eclipse.jdt.internal.ui.text.JavaReconciler] DEBUG com.incquerylabs.evm.jdt.ui.JavaProjectHandler  - [Working copy] B.java[*]: {AST AFFECTED}
```

#### Close unmodified file *B*

```java
[main] DEBUG com.incquerylabs.evm.jdt.ui.JavaProjectHandler  - Java Model[*]: {CHILDREN}
	test[*]: {CHILDREN}
		src[*]: {CHILDREN}
			test[*]: {CHILDREN}
				B.java[*]: {PRIMARY WORKING COPY}
```

#### Delete closed file *B*

```java
[ModalContext] DEBUG com.incquerylabs.evm.jdt.ui.JavaProjectHandler  - Java Model[*]: {CHILDREN}
	test[*]: {CHILDREN}
		src[*]: {CHILDREN}
			test[*]: {CHILDREN}
				B.java[-]: {}
```

#### Restore deleted file *B*

```java
[main] DEBUG com.incquerylabs.evm.jdt.ui.JavaProjectHandler  - Java Model[*]: {CHILDREN}
	test[*]: {CHILDREN}
		src[*]: {CHILDREN}
			test[*]: {CHILDREN}
				B.java[+]: {}
```