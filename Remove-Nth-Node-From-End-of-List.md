* 풀이: 2021년 3월 13일
* 기록: 2021년 3월 14일

저는 LeetCode Explore에서 Introduction to Data Strucutre 과정을 따라가고 있기에 https://leetcode.com/explore/learn/card/linked-list/214/two-pointer-technique/1296/ 에서 풀었지만, 원래 문제는 https://leetcode.com/problems/remove-nth-node-from-end-of-list/ 에 있습니다.

어떤 연결 리스트의 head 가 주어졌을 때, 그 연결 리스트의 끝에서 `n`번째 노드를 제거하고, 연결 리스트의 head를 리턴하라는 문제입니다. 
예를 들어, `[1, 2, 3, 4, 5]` 라는 리스트가 주어지고, `n`은 `2` 로 주어진다고 해 봅시다. 
그렇다면 뒤에서 2번째인 4가 제거되어, 리턴된 head가 가리키는 연결 리스트는 `[1, 2, 3, 5]` 가 됩니다.

여러가지 방법이 있겠지만, 리스트를 한 번만 순회하며 처리할 수 있는 방법을 생각해 봅시다. 

`slow` 와 `fast` 라는 두 개의 포인터를 가지고 연결 리스트를 순회하는 Two pointer 라는 기법을 생각해 볼 수 있습니다.
좀 더 구체적으로는,  `fast`가 `null` 일때, `slow.next` 를 제거할 수 있게 되면 좋을 것 같습니다. 왜냐하면, 다음과 같이 간단히 처리할 수 있기 때문입니다.

```java
while (fast != null) {
    slow = slow.next;
    fast = fast.next;
}

slow.next = slow.next.next;
```

위와 같이 처리했을 때 문제의 조건에 맞게 되려면, `[1, 2, 3, 4, 5]` 가 주어지고 `n = 2`인 예제에서
`slow`는 3, `fast` 는 5를 지나 `null` 이어야 합니다. 
즉, `fast`가 연결 리스트의 끝에 도달했을 때, `slow`가 끝에서 `n+1` 번째 노드를 가리키도록 하면 됩니다.

그리고 한 가지 더 신경써야 할 점은, 우리는 연결 리스트의 head를 리턴해야 하는데, 제거 대상인 노드가 원래 연결 리스트의 head일 수도 있다는 것입니다. 따라서 다음과 같이, 주어진 head 를 `next`로 가리키는 `ListNode`를 만듭니다.

```java
ListNode dummyHead = new ListNode(0);
dummyHead.next = head;
```

그리고 `slow`와 `fast` 모두 `dummyHead`로 부터 시작하고, `fast`는 `slow` 보다 `n+1` 앞서는 노드를 가리키게 합니다. 

```java
slow = fast = dummyHead;

for (int i = 1; i <= (n+1); i++) {
    fast = fast.next;
}
```

참고로, 문제에서 주어지는 `n`이 연결 리스트 전체의 길이인 `sz` 보다 작거나 같다는 것이 보장되기 때문에 위와 같은 `for` 문을 작성할 수 있습니다. 
위 `for` 문을 마치고 나면, `fast`는 `slow`보다 `n+1` 개 앞서게 됩니다.

따라서, `slow`와 `fast`를 계속 진행시키다가, `fast`가 `null`을 가리키게 되면, `slow.next` 노드를 제거하면 됩니다. `slow` 가 가리키는 노드는 연결 리스트의 끝에서 `n+1`번째이고, `slow.next`가 가리키는 노드는 끝에서 `n` 번째이니까요.

아래와 같이 최종 답안을 작성할 수 있습니다.

```java
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode() {}
 *     ListNode(int val) { this.val = val; }
 *     ListNode(int val, ListNode next) { this.val = val; this.next = next; }
 * }
 */
class Solution {
    public ListNode removeNthFromEnd(ListNode head, int n) {
        ListNode dummyHead = new ListNode(0);
        dummyHead.next = head;

        ListNode slow = dummyHead;
        ListNode fast = dummyHead;

        for (int i = 1; i <= (n+1); i++) {
            fast = fast.next;
        }

         while (fast != null) {
            slow = slow.next;
            fast = fast.next;
         }

         slow.next = slow.next.next;

         return dummyHead.next;
    }
}
```

[유튜버 Nick White 의 해설](https://youtu.be/XtYEEvrhemI)을 참고하였습니다. 
