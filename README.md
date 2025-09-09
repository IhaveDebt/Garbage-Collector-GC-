use std::cell::{RefCell};
use std::collections::{HashMap, HashSet};
use std::rc::Rc;

// === Value Types on the Heap ===
#[derive(Debug)]
enum ValueKind {
    Int(i32),
    Str(String),
    Cons(Gc<Value>, Gc<Value>),  // linked list node: (head, tail)
}

#[derive(Debug)]
struct Value {
    kind: ValueKind,
    marked: bool,  // for GC mark phase
}

type Gc<T> = Rc<RefCell<T>>;

// === Heap ===
struct Heap {
    objects: Vec<Gc<Value>>,
}

impl Heap {
    fn new() -> Self {
        Heap {
            objects: Vec::new(),
        }
    }
    
    fn allocate(&mut self, kind: ValueKind) -> Gc<Value> {
        let val = Rc::new(RefCell::new(Value { kind, marked: false }));
        self.objects.push(val.clone());
        val
    }
    
    // Mark all reachable objects starting from roots
    fn mark_from_roots(&self, roots: &[Gc<Value>]) {
        for root in roots {
            self.mark(root);
        }
    }
    
    fn mark(&self, obj: &Gc<Value>) {
        let mut val = obj.borrow_mut();
        if val.marked {
            return; // already marked
        }
        val.marked = true;
        match &val.kind {
            ValueKind::Cons(head, tail) => {
                drop(val); // drop borrow before recursion
                self.mark(head);
                self.mark(tail);
            }
            _ => {}
        }
    }
    
    // Sweep phase: remove unmarked objects from heap
    fn sweep(&mut self) {
        self.objects.retain(|obj| {
            let mut val = obj.borrow_mut();
            if val.marked {
                val.marked = false; // reset for next GC cycle
                true
            } else {
                // println!("GC freeing object: {:?}", val);
                false
            }
        });
    }
    
    fn collect_garbage(&mut self, roots: &[Gc<Value>]) {
        self.mark_from_roots(roots);
        self.sweep();
    }
    
    fn debug_print(&self) {
        println!("Heap objects:");
        for obj in &self.objects {
            println!("{:?}", obj.borrow());
        }
    }
}

// === Demo usage ===

fn main() {
    let mut heap = Heap::new();
    
    // Create some values
    let val1 = heap.allocate(ValueKind::Int(42));
    let val2 = heap.allocate(ValueKind::Str("hello".to_string()));
    
    // Create a linked list (Cons 1 (Cons 2 Nil))
    let nil = heap.allocate(ValueKind::Str("Nil".to_string()));
    let cons2 = heap.allocate(ValueKind::Cons(heap.allocate(ValueKind::Int(2)), nil.clone()));
    let cons1 = heap.allocate(ValueKind::Cons(heap.allocate(ValueKind::Int(1)), cons2.clone()));
    
    // Roots: val1 and cons1 are "in use"
    let roots = vec![val1.clone(), cons1.clone()];
    
    println!("Before GC:");
    heap.debug_print();
    
    // Run GC: should keep val1, cons1, cons2, and their reachable values; free val2 and nil
    heap.collect_garbage(&roots);
    
    println!("\nAfter GC:");
    heap.debug_print();
    
    // If we remove roots and run GC again:
    let roots_empty: Vec<Gc<Value>> = vec![];
    heap.collect_garbage(&roots_empty);
    
    println!("\nAfter GC with no roots:");
    heap.debug_print();
}
