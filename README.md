# LabMstDAA
college lab Mid Semester Test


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
    public ListNode partition(ListNode head, int x) {
        
        ListNode behindHead=new ListNode(0);
        ListNode behind=behindHead;
        ListNode afterHead=new ListNode(0);
        ListNode after=afterHead;

        ListNode temp=head;
        while(temp!=null){
            if(temp.val<x){
                behind.next=temp;
                behind=behind.next;
            }else if(temp.val>=x){
                after.next=temp;
                after=after.next;
            }

            temp=temp.next;
        }

        after.next=null;
        behind.next=afterHead.next;
        return behindHead.next;
        
    }
}
