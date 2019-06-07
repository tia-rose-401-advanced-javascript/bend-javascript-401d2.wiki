Stacks
  * Consists of nodes
      * References the next node but does not reference it’s previous
  * Push = nodes/items that are put into the stack = O(1)
  * Pop = nodes/items that are removed from the stack = O(1)
  * Top = top of the stack
  * Peek = you will view the top node in the stack = O(1);
     * If the stack is empty, you can’t peek instead you will receive a nullReferenceException if you try to pop
  * FILO – First In Last Out; First item in the stack is the last one to come out
  * LIFO – Last In First Out; Last item in the stack is the first one out

Queue

  * Enqueue = Nodes/items that are added to the queue = O(1)
  * Dequeue = Nodes/items that are removed from the queue = O(1)
  * Front = The front/first node of the queue
  * Rear = The rear/last node of the queue
  * Peek = you will view the top node in the stack = O(1);
    * If the stack is empty, you can’t peek instead you will receive a nullReferenceException
  * FIFO – First In First Out; First item in the queue is the first one out of the queue
  * LILO – Last In Last Out; Last item in the queue is the last one our of the queue