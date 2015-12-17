This page collects the delta printouts from the Java Core notifications for different operations.

### File level modifications

#### Open existing file *B*

```java
[main] DEBUG com.incquerylabs.evm.jdt.ui.JavaProjectHandler  - Java Model[*]: {CHILDREN}
	test[*]: {CHILDREN}
		src[*]: {CHILDREN}
			test[*]: {CHILDREN}
				[Working copy] B.java[*]: {PRIMARY WORKING COPY}
```

When AST is ready:
```java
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

#### Save modified file *A*

```java
[main] DEBUG com.incquerylabs.evm.jdt.ui.JavaProjectHandler  - Java Model[*]: {CHILDREN}
	test[*]: {CHILDREN}
		src[*]: {CHILDREN}
			test[*]: {CHILDREN}
				[Working copy] A.java[*]: {PRIMARY RESOURCE}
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

#### Create new class *C*

1. File created:

  ```java
  [ModalContext] DEBUG com.incquerylabs.evm.jdt.ui.JavaProjectHandler  - Java Model[*]: {CHILDREN}
	test[*]: {CHILDREN}
		src[*]: {CHILDREN}
			test[*]: {CHILDREN}
				C.java[+]: {}
  ```

1. Java model modified:

  ```java
  [ModalContext] DEBUG com.incquerylabs.evm.jdt.ui.JavaProjectHandler  - C.java[*]: {CHILDREN | FINE GRAINED}
	package test[+]: {}
	C[+]: {}
  ```

1. File is opened in editor:

  ```java
  [main] DEBUG com.incquerylabs.evm.jdt.ui.JavaProjectHandler  - Java Model[*]: {CHILDREN}
	test[*]: {CHILDREN}
		src[*]: {CHILDREN}
			test[*]: {CHILDREN}
				[Working copy] C.java[*]: {PRIMARY WORKING COPY}
  ```

1. When AST is ready:

  ```java
  [org.eclipse.jdt.internal.ui.text.JavaReconciler] DEBUG com.incquerylabs.evm.jdt.ui.JavaProjectHandler  - [Working copy] C.java[*]: {AST AFFECTED}
  ```

#### Rename file *B* to *E*

```java
[ModalContext] DEBUG com.incquerylabs.evm.jdt.ui.JavaProjectHandler  - Java Model[*]: {CHILDREN}
	test[*]: {CHILDREN}
		src[*]: {CHILDREN}
			test[*]: {CHILDREN}
				B.java[-]: {MOVED_TO(E.java [in test [in src [in test]]])}
				E.java[+]: {MOVED_FROM(B.java [in test [in src [in test]]])}
```

### File internal modifications

#### Change modifiers of class *E*

```java
[org.eclipse.jdt.internal.ui.text.JavaReconciler] DEBUG com.incquerylabs.evm.jdt.ui.JavaProjectHandler  - [Working copy] E.java[*]: {CHILDREN | FINE GRAINED | AST AFFECTED}
	E[*]: {MODIFIERS CHANGED}
```

Modifiers include: `public,protected,private,static,final,abstract`

#### Change type of field *c* in class *E*

```java
[org.eclipse.jdt.internal.ui.text.JavaReconciler] DEBUG com.incquerylabs.evm.jdt.ui.JavaProjectHandler  - [Working copy] E.java[*]: {CHILDREN | FINE GRAINED | AST AFFECTED}
	E[*]: {CHILDREN | FINE GRAINED}
		c[*]: {CONTENT}
```

#### Rename field *c* to *cd* in class *E*

```java
[org.eclipse.jdt.internal.ui.text.JavaReconciler] DEBUG com.incquerylabs.evm.jdt.ui.JavaProjectHandler  - [Working copy] E.java[*]: {CHILDREN | FINE GRAINED | AST AFFECTED}
	E[*]: {CHILDREN | FINE GRAINED}
		cd[+]: {}
		c[-]: {}
```

#### Change field *c* to public in class *E*

```java
[org.eclipse.jdt.internal.ui.text.JavaReconciler] DEBUG com.incquerylabs.evm.jdt.ui.JavaProjectHandler  - [Working copy] E.java[*]: {CHILDREN | FINE GRAINED | AST AFFECTED}
	E[*]: {CHILDREN | FINE GRAINED}
		cd[*]: {MODIFIERS CHANGED}
```

Modifiers include: `public,protected,private,static,final,abstract`

#### Change initializers of field *c* in class *E*

```java
[org.eclipse.jdt.internal.ui.text.JavaReconciler] DEBUG com.incquerylabs.evm.jdt.ui.JavaProjectHandler  - [Working copy] E.java[*]: {CONTENT | FINE GRAINED | AST AFFECTED}
```