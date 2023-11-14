# Wiki


# Design


- **exec2 함수 :**

exec2에서는 스택페이지의 개수를 조절하기 위해 exec을 참고해 구현했습니다. exec의 거의 모든 부분을 그대로 가지고 왔지만, stacksize를 조절하기 위해 공간/ 페이지를 할당하는 부분만을 수정해 구현했습니다.

- **setmemorylimit 함수 :**

process마다의 가질 수 있는 메모리의 한계값을 설정할 수 있게 구현했습니다.

그리고 이 한계값을 이용해 메모리 할당을 조절하는 것은 하나의 함수에서만 시행할 수 있게 하는 것이 디자인에 좋아보여 , `growproc()` 을 통해서만 메모리를 할당하고, 이곳에서만 한계 메모리를 이용해 조절합니다.

- **pmanager**

pmanager의 경우에는 sh.c를 참고해 shell과 유사한 형태로 만들었습니다.

왜냐하면, shell의 경우에도 다양한 명령어를 입력받고, 그 결과를 보여주기 때문에 활용하기 좋다고 생각했습니다.

또, execute 명령어시, 백그라운드에서 수행되게 하기 위해, shell의 백그라운드 디자인과 유사하게, 구현했습니다.

pmanager 프로세스가 fork를 통해, 자식프로세스1을 만들고, 자식 프로세스1에서 또, fork를 통해 자식 프로세스2를 만들어 그곳에서 exec를 수행해 함수를 실행하고, 그 이후 자식 프로세스 1을 종료해 pmanager 프로세스를 깨우는 식으로 pmanager는 실행되면서 백그라운드에서 자식프로세스2가 exec된 함수가 실행되게 했습니다.

→ 물론 이 방식의 단점은 자식프로세스2의 부모프로세스(자식프로세스1)가 자식프로세스2보다 먼저 종료되어 자식프로세스2가 좀비 프로세스가 되어 zombie라는 결과물이 출력됩니다.

다른 명령어들의 경우에는 기존의 함수와 구현한 함수들을 활용해 구현했습니다.

- **LWP**

우선 기존의 proc.h를 이용해 lwp를 디자인했습니다.

→ LWP( Light - weight process ) 의 경우에는 process와 유사하게 볼 수 있기 때문에 `struct proc`을

 process(main thread)로 보든가, thread(lwp)로 바라보든가 두가지로 디자인했습니다.

**thread_create :**

thread를 생성하는 함수의 경우에는 process를 생성하는 것과 유사하게 fork 함수와 유사하게 구현했습니다. 또, 함수를 fork한 thread에서 실행해야 하기 때문에 exec 함수의 부분 또한 활용해 구현했습니다.

하지만, page table의 경우에는 thread를 생성할 때에는 따로 생성하지 않고, thread_create를 부른, thread나 프로세스에서의 page table(`pde_t* pgdir`)에서 추가로 스택 페이지를 할당해 설정했습니다.

→ thread를 다양한 곳에서 제작할 수 있기 때문에 사이즈 관리를 위해 thread의 main thread ( process ) 사이즈를 계속해서 업데이트해줬습니다.

**thread_exit :**

thread를 빠져나가는 함수이기 때문에, process를 zombie모드로 바꾸어 제거해주는 exit() 함수와 유사하게 구현했습니다.

thread를 정리해주는 proc은 thread의 메인 thread가 아니라, thread를 create한 부모 프로세스나, thread에서 정리할 수 있게 했습니다. ( thread_create를 어디에서나 부를 수 있으므로)

**thread_join :**

thread를 정리해주는 함수이기 때문에, process에서 wait() 함수와 유사하게 구현했습니다.

이를 통해 thread들이 빠져나갈 때마다, 관련데이터들을 정리해주었습니다.

다만, thread를 정리해줄 때에 thread의 page table(`pde_t* pgdir`)을 바로 정리하는 것이 아니라, process( main thread )에 해당하는 thread가 모두 지워졌을 때 deallocuvm를 통해 thread들에 해당된 page table을 모두 지워주었고, process가 빠져나갈 때, 페이지를 free해주는 방식으로 구현했습니다.

→ 다음과 같이 구현한 이유는, thread가 빠져나갈 때마다, deallocuvm를 하는 경우, process가 사용 중인 메모리 공간의 사이즈를 관리하기 힘들고, thread가 빠져나가는 중에 create가 이루어지는 경우, 페이지 테이블 복사하는 과정에서 에러가 발생하기 때문입니다. 

- **SYSTEM CALLS**

**fork :**

fork의 경우에 만일 process에서 fork가 일어난다면, process에 할당된 부분만을 복사해 새로운 페이지 테이블을 만들고, thread에서 fork가 일어난다면, 해당 thread가 가지고 있는 page table의 사이즈만큼, 가지게 해서 구현했습니다. 나머지는 기존 fork와 동일하게 구현했습니다.

→ page table을 최소한으로 사용하기 위해,  fork를 할때 늘어난 size의 크기만큼 다 복사하는 것이 아니라, 늘어나기 전 size를 저장해두었다가, 그만큼만 복사해주었습니다.

**exec :** 

exec이 실행되는 경우 exec이 실행된 thread에서 exec이 일어나게 하기 위해, exec 를 실행했을 경우에는 exec이 실행된 thread나 process( main thread ) 를 제외한 나머지, thread, process를 정리하는 식으로 구현했습니다.

**sbrk :**

process( main thread ) 가 thread나 main thread 들의 page table size를 관리하기 때문에, sbrk를 수행할 때마다, main thread의 sz를 변가지고 와 변경하고, 이를 기준으로 메모리를 할당할 수 있게 했습니다. 

→ main thread에서 memory limit 또한 관리하기 때문에, process의 size를 보고 결정하게 구현했습니다.

**kill :**

kill 함수 자체는 변경을 하지 않았습니다. 다만, kill함수가 수행되면, trap.c에서 exit() 함수를 선언하기 때문에 exit의 함수를 바꾸어 구현했습니다. 

기존 wait() 함수와 같은 방식으로 thread들을 정리해주었습니다. 

kill이 수행되면 process와 모든 thread들이 정리되어야 하기 때문에, thread들을 main_thread를 통해 정리 해주고, main process는 thread들이 모두 정리되면 마지막에 정리하도록 구현했습니다

→ thread들을 thread_create를 한 thread나 process에서 정리하지 않고, main thread에서 정리해주는 이유는 thread들을 한번에 정리해주기 위해서 입니다.

**sleep :**

LWP에서 thread를 proc.h에서 확장해 구현했기 때문에, 기존 sleep함수를 건드리지 않아도, thread에서 각자 sleep이 되도록 구현했습니다.

**pipe :**

thread들 사이에 ptable.lock을 걸어 자연스럽게 thread들의 각각의 화면이 출력되도록 했습니다.

# Implement

---

### pmanager.c

```c
int main(){
	// ...
	char command[5][60]={{NULL}};
	int command_num = 0;
	int j = 0;
	for(int i = 0; i < strlen(input); i++){
	    if(input[i] == ' ' || input[i] == '\n'){
	        j=0;
	        command_num++;
	        if(command_num == 5){
	            printf(1,"too many arguments\n");
	        }
	        continue;
	    }
	    command[command_num][j] = input[i];
	    j++; 
	}
	// ...
}
```

→ 명령어를 입력받아 split해주는 함수

sh.c 에 있는 함수들을 활용해 구성했습니다. sh와 다른 점이 있다면, split 해주는 함수를 구현해 입력된 명령어를 split을 통해 입력된 명령어의 개수와 각 명령들을 분석해 코드를 구현했습니다.

→ background 실행 (execute 명령어)의  경우 어쩔 수 없이, 고아 프로세스가 발생해 zombie라는 출력이 나옵니다.

### proc.h & proc.c

```cpp
// proc.h
#define thread_t  int // for thread id type

// proc.c
int nexttid = 1;
```

thread의 매개변수 값 설정

```cpp
struct proc {    
	//project2
  thread_t tid; // thread id
  int thread; // 0이면 process, 1이면 thread 
  struct proc *thread_parent;  // Parent thread -> parent that made the thread
  struct proc *process;    // main thread

  uint max_memory; // process's max memory
  int stack_size; // process's stack size

  void* retval;

  uint process_sz; // process's memory size
  uint thread_sz; // thread's memory size - thread create 될 당시의 sz

};
```

struct proc 을 활용해 thread를 표현하기 위해 추가해준 부분들

**`thread_t tid :`** thread들의 id - nexttid를 통해 nextpid와 유사하게 구현,  thread이면 1부터 시작해 nextpid 와 같이 선언된다. process이면 그 값이 0 이다

**`int thread :`**

LWP( Light - weight process ) 의 경우에는 process와 유사하게 볼 수 있기 때문에 proc자체를 thread로 볼 것인지, process로 볼 것인지 판단할 수 있게 `int thread` 로 표현했습니다.

**`struct proc* thread_parent :`** thread를 생성한 parent입니다. - thread_create이 어디에서도 가능하기에 추가

**`strcut proc* process :`** thread가 생성된 main thread

**`void retval* :`** thread에서 실행하는 함수가 리턴하는 값을 저장하는 주소

**`uint process_sz :`** process를 처음 만들때의 size (exec 되었을 때의 사이즈 ) → 나중에 fork할 때 활용하기 위해 저장

**`uint thread_sz :`**  thread가 처음 create 되었을 때의 size 위와 마찬가지로 fork가 thread에서 이루어졌을 때의 size 값을 위해 저장

**`growproc(int n) :`**

```c
int
growproc(int n)
{
  uint sz,max_sz;
  struct proc *curproc = myproc();
  if(curproc->thread == 0){
    sz = curproc->sz;
    max_sz = curproc->max_memory;
  }
  else{
    sz = curproc->process->sz;
    max_sz = curproc->process->max_memory;
  }
  // 새롭게 메모리를 할당받을 경우, memory limit을 넘는지 확인
  if(max_sz != 0){
    if(sz + n > max_sz){
      cprintf("max memory : %d > %d\n",sz + n,max_sz);
      process_list(); // for debug
      return -1;
    }
  }

  if(n > 0){
    if((sz = allocuvm(curproc->pgdir, sz, sz + n)) == 0)
      return -1;
  } else if(n < 0){
    if((sz = deallocuvm(curproc->pgdir, sz, sz + n)) == 0)
      return -1;
  }
  
  if(curproc->thread == 0)
    curproc->sz = sz;
  else
    curproc->process->sz = sz;
  switchuvm(curproc);
  return 0;
}
```

메모리를 새롭게 할당받을 경우, 한계를 넘어가는지 확인 및 할당 메모리의 size만큼 값을 업데이트

→ 여러 thread에서 동시에 불러도 메모리가 겹치지 않게 하기위해 process( main thread )의 size를 변화시키거나, thread가 만들어진 process의 size를 변화시켜 / process에서 size를 관리하게 했습니다.

→ 이 함수에서만 메모리가 한계를 넘어가는지 확인합니다. 그 이유는, 한계 메모리는 프로세스가 실행되었을 경웨 정의할 수 있고, process가 한번 실행되고 난 이후에 메모리를 추가로 할당해주는 함수는 `growproc()` 만 존재하기 때문입니다.

→ thread_create에서 할당하는 경우에도 growproc을 통해 할당합니다.

**`fork() :`**

fork의 경우에는 thread에서 불렀을 때와 process를 불렀을 때를 구별해서 구현했습니다. 

process에서 fork할 때에는 `if((np->pgdir = copyuvm(curproc->pgdir, curproc->process_sz)) == 0)`와 같이 process_sz까지의 page table을 복사했고, thread에서 복사하는 경우에는 
`if((np->pgdir = copyuvm(curproc->pgdir, curproc->thread_sz)) == 0)`와 같이 구련했습니다.

디자인에서 말한, 메모리를 최소한으로 복사하기 위하여 다음과 같이 구성 

```c
fork(){
	//...

	if(curproc->thread == 0){ 
	  cprintf("process fork\n");
	  // Copy page table ~process_sz from proc.
	  if((np->pgdir = copyuvm(curproc->pgdir, curproc->process_sz)) == 0){
	    kfree(np->kstack);
	    np->kstack = 0;
	    np->state = UNUSED;
	    return -1;
	  }
	  np->sz = curproc->process_sz; // process를 생성할 때의 size를 가지고 감

	//...	

	else{
    cprintf("thread fork\n");

    // Copy process ~ thread_sz.
    if((np->pgdir = copyuvm(curproc->pgdir, curproc->thread_sz)) == 0){
      kfree(np->kstack);
      np->kstack = 0;
      np->state = UNUSED;
      return -1;
    }
    np->sz = curproc->thread_sz;// thread가 구성될 때의 size를 가지고 감
    np->parent = curproc;
    *np->tf = *curproc->tf;

	//...

	acquire(&ptable.lock);

  np->state = RUNNABLE;
  np->tid = 0;
  np->thread = 0;
  np->thread_parent = 0;
  np->stack_size = curproc->stack_size;
  np->max_memory = curproc->max_memory;
  np->process_sz = curproc->process_sz;

  release(&ptable.lock);
}
```

다음과 같이 fork하는 경우 stack_size와 memory limit은 복사해서 fork했습니다.

**`exit() :`**

kill 함수를 활용해 exit이 실행되었을 때 다른 process와 thread를 정리할 수 있게 구현

```c
void
exit(void)
{
	//...
  // when exit() is called in the process without calling thread_join()
  int thread_num = 0; // not exited thread number of the process
  if(curproc->thread == 0){
    acquire(&ptable.lock);
    for(;;){
      //...
      }
      if(thread_num == 0){ // only main thread is alive
        release(&ptable.lock);
        break;;
      }
      sleep(curproc, &ptable.lock);
    }
  }
  // Close all open files.
	//...
  acquire(&ptable.lock);

  // Parent might be sleeping in wait().
  if(curproc->thread == 0){
    wakeup1(curproc->parent);
  }
	// thread에서 exit()이 호출됨 -> 모든 process needs to exit() -> process에서 exit()한 것과 같은 효과 
  else{ 
		curproc->process->killed = 1;
    wakeup1(curproc->process);
  }
  //wakeup1(curproc->parent);
	//...
}
```

기존 exit과 유사하지만, 처음 if문을 통해 process( main thread ) 에서 thread_join 이전에 exit()이 실행되는 경우 wait을 활용해 process들이 가지고 있는 thread들을 정리했습니다.

→ 이미 좀비라면, 변수들 정리, 좀비가 아니라면 강제로 kill ( 강제로 kill을 할 때 kill() 함수를 활용)

→ 강제로 변수들을 정리해 죽이는 것이 아니라, killed = 1을 통해 exit() 함수가 각 thread에서도 불릴 수 있도록 코드를 구성해 thread들을 정리했습니다.

**`wakeup1(...)`**

1. 이후 만약 프로세스에서 exit이 되었다면, 프로세스의 부모를 깨웁니다.
2.  만약 exit() 함수가 thread에서 실행되었다면, thread가 속한 process와 thread들을 모두 죽여야 하기 때문에, exit()이 process( main thread ) 에서 불린 것과 똑같은 효과를 얻기 위해 `curproc→process→killed = 1` 을 통해 process를 죽이고, process를 깨워 process에서 exit이 된 것가 같은 효과를 얻었습니다.

**`wait() :`**

wait 함수의 경우는 기존 함수와 거의 동일합니다.

```c
wait()
{
	//...	
	if(p->thread == 0)
	  freevm(p->pgdir); // thread인 경우에는 지우면 안된다. - 하나의 테이블은 한번만 지워야 한다
	//...
}
```

다른 점이 있다면, 자식의 존재 여부를 파악할 때 thread를 만든 경우에도 자식이 존재한다고 코드를 구성했고, page table의 경우에는 한번만 정리되어야 하기 때문에 process가 정리될 때 같이 정리될 수 있게 구성했습니다.

→ thread가 정리될 때에는 뒤에 나올 `thread_clear(int pid)` 를 통해 구현했습니다.

**`process_list() :`**

pamanager에서 활용 & 코드 테스트를 하면서 활용했습니다. 표와 같이 깔끔한 모양으로 출력하기 위해 `int_len()` 이라는 함수를 활요했습니다.

또, pmanager에서 list를 출력할 때 background에서 수행중인 결과 동시에 나오지 않게 하기 위해 (표의 모습을 유지하기 위해) lock을 걸었습니다.

**`process_list_nolock() :`**

디버깅을 하기 위해 aquire()를 하는 부분이 없는 함수, lock이 걸려 있는 경우에도 결과값들을 출력하기 위해서 구현했습니다.

**`setmemorylimit() :`**

```c
int 
setmemorylimit(int pid, int limit)
{
  struct proc *p;
  cprintf("%d pid SYSCALL: SET MEMORYLIMIT %d\n",pid,limit);

  // limit 바이트가 음수이면 에러
  if(limit < 0){
    cprintf("limit is negative"); // panic으로 바꿔야함
    return -1;
  }
  int flag = 0; // for checking if pid exist
  int error = 0;
  
  acquire(&ptable.lock);
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->pid == pid && p->thread == 0){
      // check if current memory is larger than limit memory
      if(p->sz > limit && limit != 0){
        error = 1;
        break;
      }
      p->max_memory = limit;
      flag = 1;
      break;
    }
  }

  // current memory보다 한계 메모리를 적게 설정했을 경우
  if(error == 1){
    cprintf("limit memory is smaller than current memory\n"); 
    release(&ptable.lock);
    return -1;
  }
  // check if pid exist
  if(flag == 0){
    cprintf("pid is not exist\n"); 
    release(&ptable.lock);
    return -1;
  }

  release(&ptable.lock);
  return 0;

}
```

한계 메모리가 음수인 경우, pid가 존재하지 않는 경우, 한계메모리가 현재 메모리보다 작은 경우 등의 에러를 체크했습니다.

**`thread_create() :`**

```c
thread_create()
{
	//... fork part
	acquire(&ptable.lock);
  curproc->sz = PGROUNDUP(curproc->sz);
  
  if(growproc(2*PGSIZE) < 0){ // 2 pagesize 만큼 메모리를 할당
    cprintf("growproc error\n");
    return -1;
  }
  clearpteu(curproc->pgdir, (char*)(curproc->sz - 2*PGSIZE));

  np->thread = 1; // thread라는 의미
  np->pgdir = curproc->pgdir; // 새롭게 page table을 만들지 않고, 기존의 page table을 사용
  np->sz = curproc->sz;
  np->thread_sz = curproc->sz; // thread가 만들어질 때의 size 
  np->pid = curproc->pid;
  *np->tf = *curproc->tf;
  np->tid = nexttid++;
  np->parent = curproc->parent; // parent 자체는 process의 parent를 따라감 
  np->thread_parent = curproc; // thread를 create한 thread or process
  np->process = curproc->process;
  
  *thread = np->tid; // return 값을 위해 thread id를 저장

  for(struct proc *p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->pid == curproc->pid && p->thread == 0){
      p->sz = curproc->sz;
    }
  }

  release(&ptable.lock);

	//exec part
	uint argc, sz, sp, ustack[4]; // start_routine의 매개변수는 struct* 한개이다.
  argc = 1;
  sz = np->sz;
  sp = sz;
  
  ustack[0] = 0xffffffff;
  ustack[1] = (uint)arg;
  sp = sp - (argc+1)*4;
  if(copyout(np->pgdir, sp, ustack, (argc+1)*4) < 0){
    cprintf("copyout error1\n");
    return -1;
  }

  // Clear %eax so that fork returns 0 in the child.
  np->tf->eax = 0;
  np->tf->eip = (uint)start_routine;  // start_routine
  np->tf->esp = sp;

	//...
	np->stack_size = 1;
	//...
}
```

thread를 생성하는 것은 fork 함수를 활용해 구현했습니다.

다른 점이 있다면, page table을 복사해서 새롭게 만드는 것이 아니라, 2 stack page 만큼을 추가로 할당한 후 기존의 page table을 같이 사용합니다.

thread의 값들은 위와 같이 구성한 이유는 주석에 나와있습니다.

thread가 함수를 실행하는 부분은 exec 부분에서 함수를 수행시키는 방법을 참고해 구성했습니다.

thread의 스택 사이즈는 가드 페이지를 제외하고는 1개이기 때문에 1이라고 저장했습니다.

**`thread_exit() :`**

```c
thread_exit()
{
	//...
	acquire(&ptable.lock);

  // Parent might be sleeping in wait().
  wakeup1(curproc->thread_parent); // thread를 생성한 thread or process에서 정리하게 함

  // Pass abandoned children to init.
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->parent == curproc){
      p->parent = initproc;
      if(p->state == ZOMBIE)
        wakeup1(initproc);
    }
  }

  // Jump into the scheduler, never to return.
  curproc->state = ZOMBIE;
  curproc->retval = retval;
  //cprintf("retval:%d\n",retval);
  sched();
  panic("zombie exit");
}
```

thread_exit() 함수는 exit과 유사하게 만들었습니다.

다른 점이 있다면, thread의 parent를 `wakeup1` 해 데이터들을 정리하는 것이 아니라, thread를 생성한 process나 thread가 정리할 수 있게 했습니다. 

→ thread의 parent는 thread_create() 구현을 보면 알 수 있지만, thread가 들어있는 process를 만든 parent이기 때문에 위와 같이 구현했습니다.

→ process의 부모를 따라가게 구현한 이유는 process와 thread를 거의 유사하다고 볼 수 있기 때문에, 구조적으로 thread에서 다른 syscall을 실행시켰을 때 기타 에러들을 발생시키지 않게 하기 위해서 입니다.

또, 결과값을 리턴하기 위해 주소값을 통해 저장하고, 그 값을 process나 thread가 가지고 있게 했습니다.

**`thread_join() :`**

```c
thread_join()
{
	// ...
	*retval = p->retval;
  thread_clear(pid);
  release(&ptable.lock);
	// ...
}
```

기존 wait() 함수와 똑같은 구현이다. 다만, process는 이 함수를 통해 종료되는 것이 아니기 때문에 process가 종료되는 부분(`freevm(p->pgdir)`)에 대한 구현은 제거했다.

또, process의 main thread를 제외한 모든 thread들이 정리되면 thread들이 할당되어 있던 page table을 deallocate해주는 함수인 `thread_clear(pid)`를 추가해주었습니다.

**`thread_clear() :`**

pid를 가지는 thread들이 하나도 없으면 메모리를 해제한다. -> process(main thread)가 가지고 있는

```c
void 
thread_clear(int pid) 
{
  struct proc* p;
  //acquire(&ptable.lock);
  // Scan through table looking for exited children.
  struct proc* main_thread;
  int num_thread = -1;
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->state == UNUSED)
      continue;
    if(p->pid == pid && p->thread == 0){ // process 존재 여부 확인
      main_thread = p;
      num_thread++;
    }
    if(p->pid == pid && p->thread == 1){ // thread 존재 여부 확인
      main_thread = p;
      num_thread = 1;
      num_thread++;
    }

  }
  if(num_thread == 0){
    cprintf("clearing memory\n");
    deallocuvm(main_thread->pgdir, main_thread->sz, main_thread->process_sz);
    cprintf("dealloc %d ~ %d",main_thread->sz, main_thread->process_sz);
    main_thread->sz = main_thread->process_sz;
    switchuvm(main_thread);
  }
  
  //release(&ptable.lock);
}
```

process에서 main thread를 제외한 모든 thread들이 제거되었을 때 thread들에 할당되어있던 메모리를 해제해준다. → 데이터 정리 

→ 여기서 제거 해주는 이유 : 디자인에서도 설명했지만, join 중간에 다른 thread에서 fork하거나 thread_create를 하는 경우 page table을 복사하는 과정에서 문제가 발생하기 때문에 이를 해결하면서 데이터/ 메모리를 정리하기 위해 위와 같은 함수를 활용했습니다.

**`clean_thread() :`**

```c
void
clean_thread(struct proc* curproc)
{
  struct proc* p;
  acquire(&ptable.lock);
  // Scan through table looking for exited children.
  for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->state == UNUSED)
      continue;
		// 자기 자신을 제외한 thread & process
    if(p->pid == curproc->pid && p->tid != curproc->tid ){
        if(p->thread == 0){
          //freevm(p->pgdir);
        }
        kfree(p->kstack);
        p->kstack = 0;
        p->stack_size = 0;
        p->max_memory = 0;
        p->thread_parent =0;
        p->process = 0;
        p->thread = 0;
        p->tid = 0;
        p->thread_sz = 0;
        p->process_sz = 0;

        p->pid = 0;
        p->parent = 0;
        p->name[0] = 0;
        p->killed = 0;
        p->state = UNUSED;

    }
  }
  release(&ptable.lock);

  process_list();
}
```

어떤 thread나 process( main thread )가 exec를 할때 자기자신을 제외한 나머지 thread나 process를 정리해주는 함수입니다.

`freevm()` 의 경우 exec.c에서 이루어지기 때문에 실행하지는 않았습니다.

## exec.c

**`exec() :`**

```c
int
exec(char *path, char **argv)
{
	cprintf("exec syscall!\n");
  char *s, *last;
  int i, off;
  uint argc, sz, sp, ustack[3+MAXARG+1];
  struct elfhdr elf;
  struct inode *ip;
  struct proghdr ph;
  pde_t *pgdir, *oldpgdir;
  struct proc *curproc = myproc();
  clean_thread(curproc); // 나머지 thread and process 정리
	
	//...

	// Commit to the user image.
  oldpgdir = curproc->pgdir;
  curproc->pgdir = pgdir;
  curproc->sz = sz;
  curproc->process_sz = sz; // process가 실행될때의 size
  curproc->thread = 0;
```

앞서 말한 것과 같이 exec system call이 불렸을 경우, 다른 thread와 process를 정리해주기 위해 `clear_thread()` 를 실행합니다.

그 이후 exec를 통해 process가 실행되기 때문에, 실행될 당시의 size를 process에 저장해둡니다.

→ 이는 나중에 메모리를 정리할 때 사용됩니다.

**`exec2() :`**

```c
int exec2(char *path, char **argv, int stacksize)
{
	//...

	if(stacksize < 1 || stacksize > 100){
    cprintf("stacksize must be 1 ~ 100\n");
    return -1;
  }

	//...

	// Allocate two pages at the next page boundary.
  // Make the first inaccessible.  Use the second as the user stack.
  sz = PGROUNDUP(sz);
  if((sz = allocuvm(pgdir, sz, sz + (1+stacksize)*PGSIZE)) == 0) // 1 + stacksize 만큼 할당해준다 -> 1은 가드용 page
    goto bad;
  clearpteu(pgdir, (char*)(sz - (1+stacksize)*PGSIZE));
  sp = sz;

	//...
}
```

기존 exec() 함수와 굉장히 유사하게 구현했습니다. 다만, 사용할 스택페이지의 개수를 입력받기 때문에 이에 맞게 메모리를 page table에서 할당 받을 수 있도록 설정했습니다.

그리고, 입력된 매개변수가 범위를 벗어나는지도 확인했습니다.

또, 이 함수의 경우에는 thread에서는 실행되지 않기 때문에 clear_thread를 추가하지는 않았습니다.

## sysproc.c

**`sys_sbrk() :`**

```c
int
sys_sbrk(void)
{
  int addr;
  int n;
  if(argint(0, &n) < 0)
    return -1;
  if(myproc()->thread == 0)
    addr = myproc()->sz;
  else
    addr = myproc()->process->sz;
  if(growproc(n) < 0){
    return -1;
  }
  return addr;
}
```

기존 sbrk는 process의 size를 받아와 추가로 할당을 해주었습니다.

하지만, thread를 구현함에 있어, 다양한 thread에서 sbrk를 여러번 수행할 수 있기 때문에 sbrk를 통해 할당한 메모리를 공간을 관리해줄, process( main thread ) 의 size를 받아와 할당을 하도록 수정했습니다.

# Result

## <TEST>

### pmanager - 실행 화면

1. 명령어 - list

![Untitled](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/c260808f-fe22-490d-96c9-3210b512f7a6)

→ list 에서 원하는 화면 잘 출력됩니다.

1. 명령어 - execute 

![Untitled 1](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/7e1c01e4-d9c9-44f0-855e-2cb84b61760f)

→ execute의 제약 조건이 잘 수행되는지 확인하고, execute 명령어가 잘 수행되는 것을 확인하고 있습니다. ( 원하는 stack size만큼의 메모리도 할당 받은 모습을 볼 수 있습니다. )

→ background에서 잘 실행되기 때문에 다음 명령어인 list가 올바르게 입력됩니다.

 + p.s.

`background.c`

```c
#include "types.h"
#include "stat.h"
#include "user.h"

#define N  1000

void* infinite(){
    while(1){
        sleep(100000);
    }
}

int main()
{
    int tid;
    thread_create(&tid,infinite,(void*)0);
    infinite();
    return 0;
}
```

thread 하나를 생성하고 process와 같이 무한히 자드는 코드이다. → background 상태 확인에 용이

1. 명령어 - kill

![Untitled 2](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/88c9ad97-f27b-4768-bdef-fe75ca86f532)

→ kill이 잘 수행되고, kill success가 출력이 됩니다.

![Untitled 3](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/cf142e9e-dd8c-4991-84d2-8c97e8eddc1f)

→ 예외처리로 pid가 존재하지 않는 것을 kill할 경우 kill이 발생하지 않습니다.

![Untitled 4](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/5de8c5d8-3490-48e0-971d-2de3075f5acf)

→ 또, pmanager 자신고 kill되는 모습을 볼 수 있습니다. 이 경우에는 context가 교체되어 결과가 출력되지는 않았습니다.

1. 명령어 - memlim

![Untitled 5](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/1b8bf3a2-a92b-4b85-8b25-f5a88d808aeb)

→ 메모리 한계가 0 인 프로세스를 원하는 숫자로 바꾸는 것을 확인할 수 있습니다.

→ 예외처리로 프로세스보다 한계 메모리가 작은 경우에는 수행되지 않습니다.

![Untitled 6](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/e311954f-9ddb-4586-8cc9-0c2a167cc17a)

→ 해당되는 pid가 존재하지 않는 경우에도 수행되지 않습니다.

1. 명령어 - exit

![Untitled 7](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/27c76d14-0000-425d-b06b-9f55d517536f)

→ pmanager가 올바르게 종료되는 모습을 볼 수 있습니다.

→ background의 경우 무한히 돌기 때문에 pmanager가 종료되었다가 다시 실행되어도 계속 실행되고 있는 것을 확인 할 수 있습니다.

### thread_exec.c

![Untitled 8](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/594d1f22-743d-4141-a7e5-ab768e721a3a)

→ execute가  잘 실행된 것을 확인할 수 있습니다.

→ 만약 execute 된 후에 나머지 thread나 process들이 남아있었다면, "This code shouldn't be executed!!” 를 출력해야 하지만, 출력이 안된 것을 확인하면 test를 통과한 것을 확인할 수 있습니다.

→ 그 후, execute 된 함수를 수행하고 종료되어 shell이 실행되는 것을 확인할 수 있습니다.

### thread_exit.c

![Untitled 9](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/2fc8b604-2974-434c-b073-903c99f5e947)

→ thread들이 만들어지면서, thread_exit의 current_memory( sz ) 가 늘어난 것을 확인 할 수 있고, exit이 호출되자 thread들이 종료되면서 process에 thread가 안 남게 되자 `thread_clear()` 함수를 통해 메모리를 해제해주고, process가 종료되면서 shell이 실행된것을 볼 수 있습니다.

→ exec test와 마찬가지로 "This thread code shouldn't be executed!!”가 출력되지 않아 성공적으로 test를 마쳤다고 볼 수 있습니다.

### thread_kill.c

![Untitled 10](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/54032504-0d15-4ba6-8d21-93634f4c1638)

→ This code should be executed 5 times. 를 출력하는 pid = 3 인 process에서는 출력이 다섯번 일어나기 전에 kill(4)를 시행해 pid = 4인 process를 kill 한다.

→ process 4 가 kill 되는 모습을 볼 수 있고, process 3은 kill을 호출했음에도 출력까지 모두 수행한 후 thread_join을 통해 종료되는 것을 볼 수 있다. 출력은 통 5번 이루어진다.

→ test가 성공적으로 끝났다.

### thread_test.c

1. Basic test

![Untitled 11](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/636b0086-857a-4db1-85bd-705c7cbacd1c)

1. fork test

![Untitled 12](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/a732ac2b-442d-446f-a517-4236c2b8b98d)

1. sbrk test

![Untitled 13](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/687472ca-c2c4-4da1-bef6-93324e8cb794)

→ sbrk 테스트의 경우 malloc을 굉장히 많이 해 할당을 해제해줘야 하는(정리해줘야 하는) 메모리의 크기가 385064로 굉장히 큰 것을 볼 수 있습니다.

→ 모든 test를 성공적으로 통과한 것을 확인했습니다.

### setmem_test.c

![Untitled 14](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/e75c0fdb-534b-40ef-a163-06d552bda0cc)

→ sbrk test를 활용해 setmemorylimit이라는 syscall을 불렀을 때 growproc에서 메모리를 잘 제한하고 있는지 확인하는 test이다.

→ 200000이라는 메모리 제한을 걸고 난 이후 제한을 넘어가는 메모리를 할당하려고 하자, max memory error를 띄우는 모습이다. trap이 발생하지만, 이는 코딩을 하는 개발자의 몫이기 때문에 trap을 띄우면서 종료해도 test를 올바르게 통과했다고 생각할 수 있습니다.

위 테스트들을 debug를 주석처리하지 않은 채로 실행한 모습입니다.

# Trouble shooting

---

```c
thread_create()
{
	//...
	sp = (sp - (strlen(arg) + 1)) & ~3;
  if(copyout(np->pgdir, sp, arg, strlen(arg) + 1) < 0){
    cprintf("copyout error1\n");
    return -1;
  }
  ustack[0] = 0xffffffff;  // fake return PC
  ustack[1] = argc;
  ustack[2] = sp - (argc+1)*4;  // argv pointer
  ustack[3] = sp;
  ustack[4] = 0;  
  sp -= (3+argc+1) * 4;
  if(copyout(np->pgdir, sp, ustack, (3+argc+1)*4) < 0){
    cprintf("copyout error2\n");
    return -1;
  }
	//...
}

->

thread_create()
{
	//...
	ustack[0] = 0xffffffff;
  ustack[1] = (uint)arg;
  sp = sp - (argc+1)*4;
  if(copyout(np->pgdir, sp, ustack, (argc+1)*4) < 0){
    cprintf("copyout error1\n");
    return -1;
  }
	//...
}

```

1. 처음에 위와 같이 thread create을 함에 있어 exec와 같이 함수의 매개변수들을 넘겨주고 싶어, exec와 같이 구성했습니다.
    
    → thread 자체가 매개변수로 struct 구조를 입력받아 매개변수가 1개이라는 점을 이용해 위와 같이 구성했습니다.
    
    하지만, 무슨 이유에서인지 함수가 실행됨에 있어 매개변수가 잘 돌아가지 않았고, 이유를 찾다 보니, struct 구조로 매개변수를 넘겨 매개변수의 개수가 1개인데, ustack을 통해 매개변수의 개수 등의 정보를 알려주려고 하는 등.. 너무 많은 정보를 넘기려고 해 에러가 나는 것 같아, 아래와 같이 매개변수가 1개라는 정보는 컴파일 과정에서 알 것이라고 가정하고, 오직 매개변수값만을 넘겨 주었더니 잘 해결되었습니다.
    
2. 처음에 thread를 정리할 때 thread의 parent를 통해 정리하다 보니, 각종 다양한 에러와 zombie가 발생하는 것을 보고, thread를 구성하는 요소에 parent는 process 적인 요소로 보고, thread적으로 parent 요소를 추가로 구현했습니다. (`thread_parent`)
즉, thread를 생성하는 parent라는 의미에서 thread_parent를 선언해주었고, 이를 통해 각종 syscall들을 관리할 수 있었습니다.
3. 처음에 pmanager에서 background를 구현함에 있어 어려움을 겪었지만, shell을 참조해 극복했습니다.
4. thread를 kill하는 과정에서 처음에는 kill 함수에서 killed의 값을 모든 process 와 thread에서 변경해주고, 자동적으로 exit되게 만들었더니, trap이 나오고 각종 에러가 나오면서 어떻게 kill을 구현할 수 있을 까? 또, exit()이라는 syscall 어떻게 하면 다른 process와 thread를 정리할 수 있게 할 수 있을까 에 대한 고민하고 있었습니다.
이에 대한 해결책으로 wait()와 exit()의 역할을 구분해놓고 두는 것이 아닌, 과감하게 thread에서 syscall_kill이 실행된 exit()에 다른 thread들의 wait()까지 수행해주게 해 극복했습니다.
    
    → 위와 같은 생각을 하기가 조금 어려웠습니다. 왜냐하면 kill 함수를 활용해 죽이는 것이 아닌 그냥 process나 thread의 정보들을 정리해주면 에러가 나오는 듯 제 생각으로 납득할 수 없는 일들이 발생해 고생했습니다.
    
5. 처음에 lwp를 구현함에 있어서도 process와 thread를 아예 별개로 생각해, proc* 구조체 안에 thread 행렬을 만들어서 구현하려고 하는 등, 어려움이 있었습니다.