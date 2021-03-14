풀이: 2021년 3월 13일
기록: 2021년 3월 14일

저는 LeetCode Explore에서 Introduction to Data Strucutre 과정을 따라가고 있기에 https://leetcode.com/explore/learn/card/linked-list/214/two-pointer-technique/1296/ 에서 풀었지만, 원래 문제는 https://leetcode.com/problems/remove-nth-node-from-end-of-list/ 에 있습니다.

어떤 연결 리스트의 head 가 주어졌을 때, 그 연결 리스트의 끝에서 `n`번째 노드를 제거하고, 연결 리스트의 head를 리턴하라는 문제입니다. 
예를 들어, `[1, 2, 3, 4, 5]` 라는 리스트가 주어지고, `n`은 `2` 로 주어진다고 해 봅시다. 
그렇다면 뒤에서 2번째인 4가 제거되어, 리턴된 head가 가리키는 연결 리스트는 `[1, 2, 3, 5]` 가 됩니다.

여러가지 방법이 있겠지만, 리스트를 한 번만 순회하며 처리할 수 있는 방법을 생각해 봅시다. 

`slow` 와 `fast` 라는 두 개의 포인터를 가지고 연결 리스트를 순회하는 Two pointer 라는 기법을 생각해 볼 수 있습니다.
좀 더 구체적으로는,  `fast`가 `null` 일때, `slow.next` 를 제거할 수 있게 되면 좋을 것 같습니다. 왜냐하면, 다음과 같이 간단히 처리할 수 있기 때문이죠.

```java
while (fast != null) {
    slow = slow.next;
    fast = fast.next;
}

slow.next = slow.next.next;
```

위와 같이 처리했을 때 문제의 조건에 맞게 되려면, `[1, 2, 3, 4, 5]` 가 주어지고 `n = 2`인 예제에서
`slow`는 3, `fast` 는 5를 가리키고 있어야 합니다. 
즉, `fast`가 연결 리스트의 끝에 닿았을 때, `slow`가 끝에서 `n` 번째 노드를 가리키도록 할 수 있을 것 같습니다.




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
    }
}
```

[유튜버 Nick White 의 해설](https://youtu.be/XtYEEvrhemI)을 참고하였습니다. 
