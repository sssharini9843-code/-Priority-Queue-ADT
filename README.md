class PriorityQueueArray:
def __init__(self, size):
# Initialise array with a fixed maximum capacity
self.max_size = size
self.queue = [None] * size
self.count = 0

def enqueue(self, item, priority):
"""Insert a new element at the end of the array (O(1))."""
if self.count == self.max_size:
print("Queue Overflow! Cannot add more tasks.")
return

self.queue[self.count] = (item, priority)
self.count += 1
print(f"-> Enqueued: '{item}' (Priority {priority})")

def dequeue(self):
"""Find and remove the element with highest priority (O(n))."""
if self.count == 0:
return "Queue Underflow! No tasks pending."

# Search for the element with the smallest priority value
best_idx = 0
for i in range(1, self.count):
if self.queue[i][1] < self.queue[best_idx][1]:
best_idx = i

task, priority = self.queue[best_idx]

# Shift subsequent elements to maintain array continuity
for i in range(best_idx, self.count - 1):
self.queue[i] = self.queue[i + 1]

self.queue[self.count - 1] = None
self.count -= 1
return f"Completed: '{task}'"

def display(self):
"""Show all items currently waiting in the array."""
if self.count == 0:
print("\n[Queue is Empty]")
return
print("\n--- Pending Tasks (Unsorted Array) ---")
for i in range(self.count):
item, prio = self.queue[i]
print(f"Task: {item:<15} | Priority: {prio}")
print("---------------------------------------")

# Real-Time Simulation
if __name__ == "__main__":
pq = PriorityQueueArray(5)
pq.enqueue("System Update", 3)
pq.enqueue("Security Alert", 1)  # Highest Priority
pq.enqueue("User Login", 2)
pq.display()

print(f"\nAction: {pq.dequeue()}")
pq.display()



Output:
-> Enqueued: 'System Update' (Priority 3)
-> Enqueued: 'Security Alert' (Priority 1)
-> Enqueued: 'User Login' (Priority 2)

--- Pending Tasks (Unsorted Array) ---
Task: System Update   | Priority: 3
Task: Security Alert  | Priority: 1
Task: User Login      | Priority: 2
---------------------------------------

Action: Completed: 'Security Alert'

--- Pending Tasks (Unsorted Array) ---
Task: System Update   | Priority: 3
Task: User Login      | Priority: 2
--------------------------------------
