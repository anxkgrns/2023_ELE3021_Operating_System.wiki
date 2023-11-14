# Wiki

# Implement

**수정한 부분**

### proc.h

```cpp
// FOR MFLQ settings
#define MLFQ_LEVEL0 0
#define MLFQ_LEVEL1 1
#define MLFQ_LEVEL2 2

#define QUEUE_LEVEL 3 // queue level의 개수

#define MAX_GLOBAL_TICK 100 // priority boosting을 위해 global tick의 최대 

#define PASSWORD 2021076308 // 스케줄러 락 언락을 위한 비번

#define MAX_PRIORITY 3 // priority의 최대값성한 
```

초기값 세팅을 위해 구성한 요소들

```cpp
struct proc {    
	// ...
  //MLFQ settings
  int priority; //process priority
  int time_quantum; //process time quantum
  int level; // process's queue level

  //MLFQ_LEVEL level;
  int lockmode; // 0 이면 unlock, 1 이면 lock

  //for queue - linked list
  struct proc* next; 
  struct proc* prev;
};
```

queue & proc를 구성하기 위한 추가요소들

```cpp
struct mlfq_queue
{
  int size; // queue에 들어가있는 process의 개수
  struct proc* head; // queue(linked list)의 head
  struct proc* tail; // queue(linked list)의 tail
};
//struct mlfq_queue queue[QUEUE_LEVEL]; 
```

L0, L1, L2 queue 구성을 위한 요소

```c
void print_queue();
void proc_state_print(struct proc* p);
```

디버그을 위한 함수들

## proc.c

`**pinit(void)**` :

 queue 초기화를 위한 initqueue 추가

`**allocproc(void)**` : 

proc에 새롭게 추가한 부분들을 초기화

항상 새로운 프로세스가 들어올 때마다 

```cpp
void
allocproc(void) {
	// ...
	//init data
  p->level = MLFQ_LEVEL0;
  p->time_quantum = 0;
  p->priority = 3;
  p->lockmode = 0;
  p->next = 0;
  p->prev = 0;
	// ...
}
```

quantum = 0 으로 초기화되는 이유는 처음에는 proc가 runnable한 것이 아니기 때문입니다.

`**userinit(void)**` :

proc를 RUNNABLE으로 설정할 때 

queue에 proc를 집어넣는다 : `push_queue(MLFQ_LEVEL0,p)`

`**fork(void)**` :

```cpp
int fork(void){
	// ...
	np->state = RUNNABLE;
  np->level = MLFQ_LEVEL0; // 내가 추가한거
  np->time_quantum = 0; // 내가 추가한거
  np->priority = 3;
  np->lockmode = 0;
  push_queue(MLFQ_LEVEL0,np); // queue에 초기화
	// ...
}
```

allocproc() 와 같이 fork된 process를 초기화하고, state 또한 RUNNABLE로 초기화한 후 queue[0]에 집어넣습니다. ( LEVEL 0 에 초기화 )

`**scheduler(void)**` :

MLFQ로 바꾸어서 구현했습니다.

![Untitled](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/ae0a8a54-e6a6-49ee-9f44-90e01e871bd0)

다음과 같은 flow chart로 구성했습니다. 

wakeup1(void)의 함수에서 process가 SLEEPING에서 깨어날때 queue에 다시 위치를 시켜줘야 합니다. 왜냐하면, scheduler에서 queue에 있는 RUNNABLE이 아닌 process들을 모두 빼기 때문입니다.

따라서, queue에 process가 존재하는지 확인하고, queue에 process를 다시 위치시켰습니다.

**추가한 부분**

### <API>

**`getlevel():`**

**`return myproc()->level;`** 을 통해 구현했습니다

**`setPriority(int pid, int priority)`** :

ptable.lock을 걸고, 해당되는 pid의 priority를 바꿔줍니다. 해당되는 pid가 없다면 continue

**`schedulerLock(int password)`** :

ptable.lock을 걸고,

먼저, ptable을 보면서 이미 잠겨있는 proc가 있는지 확인한다. schedulerLock은 하나의 process에서만 이루어져야 하기 때문에(예외처리)

password가 일치하는지를 확인하고, 일치한다면 `ptable.globalticks = 0`으로 설정하고,  `myproc()->lockmode = 1`로 바꾸어 해당 process에서 락이 걸렸음을 명시합니다.

**`schedulerUnlock(int password)`** :

ptable.lock을 걸고, 

password가 일치하는지를 확인하고, process의 lockmode를 확인해 지금 잠겨있는 상태인지 아닌지를 확인하고, 잠겨있다면, 기존의 queue에서 process를 빼고, L0의 맨앞에 집어넣습니다.

### <QUEUE>

![Untitled 1](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/d262aebf-e577-435d-880e-27cdfb136331)

다음과 같이 큐를 구성했습니다.

큐 구현을 위한 함수들

```c
void initqueue(); // queue 초기화
void push_queue(int level, struct proc* p); 
void pop_queue(struct proc* p);
void move_queue(int level, struct proc* p);
void push_queue_head(int level, struct proc* p);
void boosting_queue();
bool queue_exist(struct proc* p);
```

**`push_queue(int level): `** 

해당하는 level의 tail에 proc에 집어넣습니다.

즉, queue에 들어갈떄에는 queue의 뒤에서부터 들어가고, 스케줄링은 앞에서부터 됩니다.

**`pop_queue(struct proc* p): `** 

p가 들어있는 level의 queue의 size를 확인하고 1이라면 queue를 비우고, 나머지의 경우에는 해당하는 proc를 그 process의 level queue에서 빼고 왼쪽으로 당긴다. 만약 head이거나, tail이였다면 당긴 후에 head, tail을 새롭게 설정합니다.

**`move_queue(struct proc* p): `** 

해당 level로 proc를 옮겨줍니다.

**`push_queue_head(int level, struct proc* p): `**

push_queue() 와는 다르게 해당 proc를 level의 queue의 head에 집어넣고, 기존 queue에 있던 process들을 오른쪽으로 밉니다.

**`boosting queue(): `** 

L0 큐부터 L1,L2 큐 순으로 & 큐의 head에 해당하는 process 부터 L0에 집어넣고, priority = 3, time_quantum = 0 으로 설정합니다.

**`queue_exist(struct proc* p): `**  

p의 level에 해당하는 queue에 p가 들어가 있는지를 확인합니다. → 예외처리에 사용됩니다. pop_queue를 하기전에 큐가 존재하는지부터 확인해 예외처리합니다.

### <DEBUG>

```cpp
void print_queue();
void proc_state_print(struct proc* p);
```

디버그를 위한 함수들

**`print_queue()`** : 

L0,L1,L2큐에 들어가있는 process들을 head부터 print한다.

**`proc_state_print(struct proc* p)`** :

p를 구성하는 여러 요소들을 출력한다. → 현재 스케줄링 되는 process

+

ptable.lock이 걸려있을 때에만 queue에 해당하는 process들을 옮기거나 값을 바꾸어주었기 때문에 따로 queue.lock이 필요하지는 않게 구현했습니다.

# Design & Result


## <queue>

![Untitled 2](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/22ae81bf-4045-4958-8854-44c8c017eabc)


큐를 다음과 같이 구성했습니다. → 일종의 linked list 처럼 구성했습니다.

큐가 추가될때에는 tail에 붙힙니다.

또, 큐에 있는 process를 사용할때에는 queue의 size를 계산하고, size가 1이상이라면 head에 있는 proc부터 스케줄링 해주었습니다. 또, 만약 process의 time_quantum을 다 사용했다면, process를 빼고 다른 level의 queue의 tail에 집어넣어주었고, time_quantum을 다 사용하지 않았다면, 기존 queue의 tail에 넣는다. 

즉, time quantum을 다 사용하지 않았다면 queue에서의 head, tail의 위치만 계속 오른쪽으로 바꾸어주고, 사용했다면, process만 뺍니다.

다음과 같이 L0,L1,L2 queue를 구성한 이유는 스케줄링되는 process들이 기존에 스케줄링 되던 순서를 기억하기 위해서입니다. setpriority나, lock등이 걸려 스케줄링 되는 방식이 달리질때마다, queue에 process 순서를 매번 새롭게 구성하는 것이 아니라 기존에 구성을 기억하기 위해 큐를 구현했습니다.

조금이라도, process들이 공평하게 cpu를 가지게 하기 위해서입니다.

## <TEST>

### MLFQ_test1 : default test

![Untitled 3](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/4fbd3e77-3409-4074-959b-2024817ef3a7)

다음과 같이 계속 pid 5, pid 6 process들이 순서대로 실행된다. 그리고, head process 또한 계속 바뀌는 것을 확인할 수 있습니다.

### + Priority Boosting

![Untitled 4](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/1dc609b3-adf7-4ee5-a56d-8ead8b27fc81)

`ptable.globalticks`가 100이 되었을 때 priority boosting을 실행합니다.

그후 queue에 들어가 있는 모습을 보면, L0 queue에 기존 queue에 들어있는 순서대로 들어가있는 모습을 볼 수 있습니다. 또, queue에 있는 것들이 스케줄링 되면서 queue의 head에 있던 process가 tail로 가는 것을 볼 수 있습니다.

![Untitled 5](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/e61c3db5-9818-4043-9cd4-1b95f49e9f2d)

test1의 경우에는 다음과 같이 pid가 큰 순서대로 L0, L1에 위치하는 시간이 길어진다. 왜냐하면, FCFS로 인해 pid가 작은게 먼저 실행되기 때문입니다. 또, priority boosting이 되면서, pid가 큰 process들은 더 오래 L0, L1에 머물게 됩니다

**schduler 알고리즘**

scheduler에서 L0, L1, L2 중 어떤 level을 선택해야 할지는, 

```c
for(p = ptable.proc ; p < &ptable.proc[NPROC]; p++){
      
      if(p->state != RUNNABLE ){
        continue;
      }
      if(p->lockmode == 1){
        lock_proc = p;
        proc_exist = true;
        break;
      }
      if(p->level < now_queue_level)
      {
        now_queue_level = p->level;
        proc_exist = true;
      }
    }
```

다음과 같은 알고리즘으로 선택합니다. ptable에 있는 process들을 보면서 RUNNABLE한 프로세스가 있는지를 우선 확인합니다. 그 후, schedulerLock이 실행된 process가 있는지 확인하고, 있다면, 그 프로세스를 스케줄러가 선택합니다. 만약 그런 process가 없다면, ptable에 있는 모든 process 중 level이 가장 작은 process를 선택합니다. 

그 후 그 process를 스케줄링 하는 것이 아니라, 그 process가 들어있는 queue를 확인하고,  그 queue에서 head를 선택한다. 왜냐하면, queue의 head부터 스케줄링 하기 위해서입니다. 

만약 process가 위치한 queue가 L2이라면, L2 queue에서 RUNNABLE한 process들을 살피면서, 그 중 가장 priority가 작은 process를 선택해 실행합니다. 이 과정에서 priority가 같다면, pid들을 비교해 작은 process를 선택합니다 왜냐하면, FCFS를 구현하기 위해서입니다.

![Untitled 6](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/9c0f9b8f-1768-4bde-9354-fb4eb8e98fbf)

위 사진을 보면, pid = 6 process가 L2 queue의 head임에도 priority가 작은 것과, 같다면 pid가 작은 pid = 4 process를 실행합니다. 또, 실행 중인 pid = 4 process는 queue의 tail에 들어가있습니다.

### MLFQ_test2 : setpriority test

![Untitled 7](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/0f9bc79e-0da7-4b13-b5ad-e850c72e3728)

set priority를 하는 순간, 기존 process의 priority를 바꾸었습니다.

또, L2 queue에서는 priority가 작은 process부터 스케줄링 되는 것을 확인할 수 있습니다.

### MLFQ_test3 : schedulerlock test

![Untitled 8](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/53fb8709-81a4-4229-a219-4fabfdd5afb5)

위와 같이 password가 틀릴때는 wrong password로 나옵니다.

![Untitled 9](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/f6002490-aa51-45c3-90b3-ebc9aa757a9f)

MLFQ_test3 2021076308 과 같이 password를 올바르게 입력하면, pid = 4가 계속 스케줄링 되는 것을 확인할 수 있습니다.

![Untitled 10](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/a8d59bec-0d06-4f33-944d-19076a1561f3)

그 후 Boosting이 되면 schedulerLock이 멈추는 것을 볼 수 있습니다.

![Untitled 11](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/bbf1a986-5bfa-4101-8171-84badebd8b3d)

위와 같이 UNLOCK이 불리는 순간 L0로 process가 바뀌고, lockmode가 0으로 바뀌어 스케줄러락이 풀리는 것을 확인할 수 있습니다.

### MLFQ_test4 : interrupt test

![Untitled 12](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/eb7e6370-c270-4d18-bdd9-b237bb6d1a29)

→ interrupt 번호가 잘 지정되고 불리는지 확인했습니다. interrupt를 통해 schedulerLock이 실행됩니다.

위 모든 test들은 debug를 주석 처리하지 않고 진행했습니다.

# Trouble shooting


1. 처음 스케줄러를 구성할 때에는 queue를 사용하지 않고, ptable만을 이용해 구성하려다 보니 디버깅을 진행하면서 스케줄링이 일정한 패턴으로 이루어지지 않는다는 것을 파악했습니다. 즉, process의 level, priority, FCFS 등의 순서는 지켜지지만, 기존에 스케줄링 되던 process 순서가 지켜지지 않는다는 문제점이 있었습니다. 
    
    이를 해결하기 위해, 결국 ptable을 이용해 스케줄링 하는 것이 아닌, queue를 linked list 형태로 만들어 스케줄링했습니다.
    
2. queue를 처음 구성함에 있어, 큐의 주소값을 제대로 저장하지 못해 trap 14 현상이 계속 발생했습니다.
    
    왜냐하면, queue를 구성하면서, process를 pop, push등을 진행합니다.  그 과정 중에서 queue를 pop하기 전에 있어, queue 안에 proc가 존재하는지 확실하지 않아 계속 panic이 발생했고, 이를 해결하기 위해 queue_exist 함수를 구성했습니다.
    
    또, queue안에서 계속해서, RUNNABLE 하지 않은 process들을 빼주고, SLEEPING 중인 process들을 깨우는 과정에서 queue안에 여러번 들어가거나, 들어가지 않아, 계속해서 주소값이 제대로 보여지지 않는 문제점들이 발생했고, 이도 queue_exist를 통해 해결했습니다. 
    
3. interrupt 번호를 지정함에 있어, user mode에서 발생하는 interrupt를 감지하는 방법을 몰라 해매고 있었습니다.
    
    이는, SETGATE를 추가하여 해결했습니다.