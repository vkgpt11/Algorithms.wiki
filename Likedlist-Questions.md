## Merge two sorted linked lists

```
# Function to merge two sorted linked list. 
def mergeLists(head1, head2): 
  
    # create a temp node NULL 
    temp = None
  
    # List1 is empty then return List2 
    if head1 is None: 
        return head2 
  
    # if List2 is empty then return List1 
    if head2 is None: 
        return head1 
  
    # If List1's data is smaller or 
    # equal to List2's data 
    if head1.data <= head2.data: 
  
        # assign temp to List1's data 
        temp = head1 
  
        # Again check List1's data is smaller or equal List2's  
        # data and call mergeLists function. 
        temp.next = mergeLists(head1.next, head2) 
          
    else: 
        # If List2's data is greater than or equal List1's  
        # data assign temp to head2 
        temp = head2 
  
        # Again check List2's data is greater or equal List's 
        # data and call mergeLists function. 
        temp.next = mergeLists(head1, head2.next) 
  
    # return the temp list. 
    return temp 
```

## Pairwise swap elements of a given linked list
Given a singly linked list, write a function to swap elements pairwise. For example, if the linked list is 1->2->3->4->5 then the function should change it to 2->1->4->3->5, and if the linked list is 1->2->3->4->5->6 then the function should change it to 2->1->4->3->6->5.

```
void pairWiseSwap(struct node *head) 
{ 
  /* There must be at-least two nodes in the list */
  if (head != NULL && head->next != NULL) 
  { 
      /* Swap the node's data with data of next node */
      swap(&head->data, &head->next->data); 
     
      /* Call pairWiseSwap() for rest of the list */
      pairWiseSwap(head->next->next); 
  }   
} 
```