2021년 3월 21일

https://leetcode.com/problems/odd-even-linked-list/

연결 리스트가 주어졌을 때, 홀수번째 위치에 있던 노드들은 앞에, 짝수번째 위치에 있던 노드들은 뒤로 보내는 문제.
시간복잡도는 `O(N)` (`N` 은 노드의 갯수), 공간복잡도는 `O(1)` 로 풀 수 있다.

`oddList`와 `evenList`를 만든다. 그리고 주어진 연결 리스트를 순회하면서, 홀수번째는 `oddList`에, 짝수번째는 `evenList`에 연결한다 (노드의 `val`을 복사하는 것이 아님!) 
개념적으로, 그러니까 그림을 그려 보면 쉬운데, 노드의 `next`를 계속 바꾸어 주는 것이라서, 구현이 좀 tricky 하다(고 하면 멍청하다는 소리를 들을 것 같긴 하지만, 솔직히 그러하다). 

와 같이 생각해서 다음과 같이 풀어서 Accepted 되었다.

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
    public ListNode oddEvenList(ListNode head) {
        
        if (head == null || head.next == null) return head;
        
        ListNode oddHead = head;
        ListNode evenHead = head.next;
        ListNode odd = oddHead, even = evenHead;
        
        while (odd.next != null && even.next != null) {
            ListNode oddNext = even.next;
            ListNode evenNext = oddNext.next;
            odd.next = oddNext;
            even.next = evenNext;
            odd = odd.next;
            even = even.next;
        }

        odd.next = evenHead;
                
        return oddHead;
    }
}
```

하지만 Solution과 비교해 보니 군더더기가 너무 많다. 괴롭지만, Accepted 되더라도 한 번 다시 review and revise 하는 습관이 필요하다. 
