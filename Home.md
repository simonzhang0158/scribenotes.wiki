# Review Topic 1: Serializable
## Example:
* T1: `R(A)` `W(A)`&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`W(A)`
* T2: &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`W(A)``R(A)`&emsp;


## Serializable? NO

Recall definition of **Serializable**: 

- If execute the schedule the end state of the database is equivalent as some serial schedule.

For this example the end result should be equivalent to either
 
(T1,T2) 
* T1:`R(A)``W(A)``W(A)`
* T2: &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`W(A)``R(A)`

(T2,T1) 
* T2: `W(A)``R(A)`
* T1: &emsp;&emsp;&emsp;&emsp;&emsp;`R(A)``W(A)``W(A)`

## Check It with Numbers:

Define `T1.W(A): A+1` `T2.W(A): A=10`

### Original:

* T1: `R(A=0)``W(A=1+0)`&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`W(A=1+0)`
* T2: &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`W(A=10)``R(A=10)`

Outcome A=1

*Note that T2.W(A) is called blind write since it is writing without reading.

### T1,T2:
* T1:`R(A=10)``W(A=1+10)``W(A=1+10)`
* T2: &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`W(A=10)``R(A=10)`

Outcome A=10


### T2,T1:
* T1: &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`R(A=10)``W(A=1+10)``W(A=1+10)`
* T2: `W(A=10)``R(A=10)`

Outcome A=11

### Original is different from T1T2 and T2T1, therefore it is not serializable

## Conflict Serializable? NO

Since we can find circle:

* T1: `R(A)``W(A)`&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`W(A)`
* T2: &emsp;&emsp;&emsp;&emsp;&emsp;`⇘``W(A)``R(A)``⇗`

## A Not Conflict Serializable But Serializable Example
* T1: `W(A)`&emsp;&emsp;&emsp;`W(A)`
* T2: &emsp;&emsp;&emsp;`R(A)`








# Review Topic 2:
* Fill factor: 50%
* DE size: 10 bytes
* Tuple size: 50 bytes
* Page Size: 500 bytes
* T1: 20,000 tuples
* Primary B+ INDEX T1(id)
* 𝜎<sub>id=10</sub>(T1) id is key

## How many pages we need to store T1? 4,000

500/2/50=5 tuple/page

20k/5=4k

On average 2k if don't use index

We can say T1 ≅ 4,000 pages


## How many pages we need to store T1 cost using index? 4

Fan out: 500/2/10=25

Height of tree=⌈log<sub>25</sub>4,000⌉=3

Cost= h+1=4
 
## Id Is Not Key Case:
We need to know selectivity, the default selectivity is 5%.
                                                        
Data pages=4,000*0.05=200 
* Note that the selectivity is on tuple but in this case we changed it into pages
cost=h+200=203


## Secondary Index Case:
Leaf pages: 20,000/25=800

Height of tree=⌈log<sub>25</sub>800⌉=3

Cost = h+1(leaf page)+1(disk)=5


## π<sub>id</sub>𝜎<sub>id=10</sub>(T1) Case:
Cost = h+1(leaf page)=4, since the we do not need the information from disk


## Overflow Pages Case:
On average each bucket has 10 pages then the page we need to read in disk will be 10

Cost = h+1(leaf page)+10(disk)=14