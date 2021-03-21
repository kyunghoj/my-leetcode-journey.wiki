2021년 3월 22일

연결 리스트가 palindrome 인지 판정하는 문제.

Easy 등급인데도 풀이가 생각이 나지 않아 힌트를 참고했다. 연결 리스트의 뒷부분을 뒤집어서 앞부분과 비교하면 된다. 뒷부분을 찾아내는 방법은 two pointer 방법 (`slow` 포인터와 `fast` 포인터를 만드는 것)을 사용하면 된다. 연결 리스트 뒤집는 것도 기억이 안 나서 다시 찾아봐야 했다.

```java
class Solution {
    public boolean isPalindrome(ListNode head) {
        ListNode slow = head, fast = head;
        
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
                
        // Reverse!
        ListNode prev = null;
        ListNode curr = null;
        if (fast == null) {
            curr = slow;
        } else {
            curr = slow.next;
        }
        while (curr != null) {
            ListNode nextTemp = curr.next;
            curr.next = prev;
            prev = curr;
            curr = nextTemp;
        }
        
        ListNode curr1 = head, curr2 = prev;
        while (curr2 != null) {
            if (curr1.val != curr2.val) return false;
            curr1 = curr1.next;
            curr2 = curr2.next;
        }
        
        return true;

    }
}
```
