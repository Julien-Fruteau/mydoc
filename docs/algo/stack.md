---
title: stack
tags:
  - algo
  - stack
---

## Stack highlights

![stack](../images/algo/stack.png)

## Implementation

=== "Rust"

    ```rust
    struct Node<T> {
        value: T,
        next: Option<Box<Node<T>>>,
    }

    pub struct Stack<T> {
        length: usize,
        head: Option<Box<Node<T>>>,
    }

    impl<T> Stack<T> {
        pub fn new() -> Self {
            Stack::<T> {
                length: 0,
                head: None,
            }
        }

        pub fn is_empty(&self) -> bool {
            self.head.is_none()
        }

        pub fn len(&self) -> usize {
            self.length
        }

        pub fn push(&mut self, _element: T) {
            self.head = Some(Box::new(Node {
                value: _element,
                next: match self.head {
                    None => None,
                    Some(_) => self.head.take(),
                },
            }));

            self.length += 1;
        }

        // v1, refined into actual pop after re-discovered map
        pub fn popv1(&mut self) -> Option<T> {
            let current_head = self.head.take();
            match current_head {
                None => None,
                Some(node) => {
                    self.length -= 1;
                    let new_head = node.next;
                    self.head = new_head;
                    Some(node.value)
                }
            }
        }

        pub fn pop(&mut self) -> Option<T> {
            self.head.take().map(|node| {
                self.length -= 1;
                self.head = node.next;
                node.value
            })
        }

        pub fn peek(&self) -> Option<&T> {
            self.head.as_ref().map(|h| &h.value)
        }

        #[must_use]
        pub fn rev(self) -> Stack<T> {
            let mut result: Stack<T> = Stack::new();
            let mut current_node = self.head;
            while let Some(v) = current_node {
                result.push(v.value);
                current_node = v.next;
            }
            result
        }
    }

    impl<T> FromIterator<T> for Stack<T> {
        fn from_iter<I: IntoIterator<Item = T>>(_iter: I) -> Self {
            let mut s: Stack<T> = Stack::new();
            for v in _iter.into_iter() {
                s.push(v);
            }
            s
        }
    }

    impl<T> From<Stack<T>> for Vec<T> {
        fn from(_linked_list: Stack<T>) -> Vec<T> {
            let mut v: Vec<T> = Vec::new();

            let mut current_node = _linked_list.head;
            while let Some(i) = current_node {
                v.push(i.value);
                current_node = i.next;
            }
            v.reverse();
            v
        }
    }
    ```

=== "Python"

    ```py
    class Node[T]:
        def __init__(self, value: T) -> None:
            self.value: T = value
            self.prev: Node[T] | None = None

        def __str__(self) -> str:
            return f"{self.value}, {self.prev}"


    class Stack[T]:
        def __init__(self) -> None:
            self.head: Node[T] | None = None
            self.length: int = 0

        def push(self, T) -> None:
            n = Node(T)

            self.length += 1

            if self.head is not None:
                n.prev = self.head

            self.head = n

        def pop(self) -> T | None:
            if self.head is None:
                return None

            self.length -= 1

            n = self.head
            self.head = n.prev

            return n.value

        def peek(self) -> T | None:
            if not self.head:
                return None
            return self.head.value

        def isEmpty(self) -> bool:
            return not self.length

    if __name__ == "__main__":
        print("testing for 🐛")
        q = Stack[int]()
        assert q.isEmpty() is True
        assert q.head is None

        q.push(1)
        assert q.peek() == 1
        assert q.length == 1
        assert q.isEmpty() is False

        q.push(2)
        assert q.head is not None
        assert q.head.value == 2

        q.push(3)
        assert q.head is not None
        assert q.head.value == 3

        print(f"q.head: {q.head}")

        v = q.pop()
        assert v == 3
        assert q.length == 2

        v = q.pop()
        assert v == 2
        assert q.length == 1

        v = q.pop()
        assert v == 1
        assert q.length == 0
        print("all good 😜")
    ```
