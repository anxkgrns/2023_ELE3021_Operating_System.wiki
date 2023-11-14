# Wiki - Project3

# Design

### [ Multi Indirect ]

- **fs.h & file.h:**

```c
#define NDIRECT 10 // 원래 12
#define NINDIRECT (BSIZE / sizeof(uint)) // 128

#define ND_INDIRECT ((BSIZE / sizeof(uint))*(BSIZE / sizeof(uint)))
#define NT_INDIRECT ((BSIZE / sizeof(uint))*(BSIZE / sizeof(uint))*(BSIZE / sizeof(uint)))

#define MAXFILE (NDIRECT + NINDIRECT /*)//*/+ ND_INDIRECT + NT_INDIRECT)
#define OLD_MAXFILE (NDIRECT + NINDIRECT)
```

NDIRECT = 10으로 변경했습니다. 

```c
// On-disk inode structure
struct dinode {
  short type;           // File type
  short major;          // Major device number (T_DEV only)
  short minor;          // Minor device number (T_DEV only)
  short nlink;          // Number of links to inode in file system
  uint size;            // Size of file (bytes)
  uint addrs[NDIRECT+1];   // Data block addresses
  uint D_addr; // double indirect
  uint T_addr; // triple indirect
  //char* path; // for symbolic link
};
```

dinode에서 addrs[11] , addrs[12]를 D_addr & T_addr로 변경했습니다.

D_addr는 Double indirect를 구현하고, T_addr는 Triple indirect를 구현하는데 사용했습니다.

Double indirect는 ND_INDIRECT(128*128)개의 block을 표현할 수 있게 했습니다.

Triple indirect는 NT_INDIRECT(128*128*128) 개의 block을 표현할 수 있게 했습니다.

Indirect가 128개의 block을 표현하는 방법에서 1번의 간접 addr로 block을 통해 구현하는 것이 아니라, 2번의 간접 addr , 3번의 간접 addr를 이용해 block을 표현하게 구현했습니다.

- **mkfs.c**

또, 이를 이용해 disk의 미리 만들어놓은 파일을 또한 불러올 수 있게끔 하기 위해 `iappend` 함수를 변형했습니다. → 이를 통해 disk에 미리 만들어 놓은 big file 또한 map을 통해 block을 할당 할 수 있도록 했습니다.

이뿐만 아니라, disk의 크기를 보고 만들어야 할 bmap block의 개수도 조정하기 위해 `balloc` 함수 또한 변형했습니다. ( 기존 파일들을 관리할 수 있게 해도, 관리 가능한 bmap이 할당되어 있지 않다면 관리할 수 없기 때문입니다.)

+ 새롭게 만들어질 파일만 multi indirect를 이용하는 것이 아니라, disk가 만들어질 때 당시에 이미 만들어진 파일 ( 유저 파일 등의 disk내의 파일 - Ex. README, 10MB.TXT ) 도 큰 파일로 표현 할 수 있게 했습니다.

### [ Symbolic link ]

- **symlink 함수 :**

link와 비슷하게 구성했습니다. 다만, link와는 다르게 ip를 새롭게 만들고, 그 symbolic link file의 ip가 original file을 redirection할 수 있게 readi, writei를 이용했습니다.

- **open 함수 :**

open함수에서는 ip를 열어서 그 ip의 fd를 return해주는 것이 아니라, ip가 가르키는(direction되어 있는) 파일의 ip를 가지고 와 그 파일의 fd를 리턴해주게 구현했습니다.

또, 만약 기존 파일이 삭제 되었다면 파일에 접근할 수 없다는 글을 띄우게 했습니다.

### [ Sync ]

- **log.c**

log 함수들이 담긴 파일을 해석해보면, log에 block의 변화된 데이터들을 가지고 있습니다. 그리고, log에서 commit을 통해 log cache에서 buffer로 block에 담긴 데이터들을 작성해주는 것을 확인할 수 있습니다. 따라서, 저는 sync함수를 구성하기 위해 commit 함수를 이용해 작성했습니다.

- **begin_op, end_op 함수**

`begin_op` 함수에서 어떤 경우에 대해 log가 sleep해 잠자는 경우인지를 파악해 `end_op`에 조건을 추가했습니다. `end_op`가 실행되고 난 이후, `begin_op`가 실행되는 구조로 프로그램이 돌아가기 때문에, 단일 process가 실행될 경우에 log가 sleep해 막히는 경우가 없게 하기 위해 begin_op의 조건을 참고해 `end_op`에서 `sync()` 하는 조건을 추가했습니다.

버퍼의 개수가 부족할 경우에는 강제로 `sync()` 를 실행할 수 있도록 했습니다.

- **sync 함수**

commit 함수를 실행하도록 한 후, fflush 된 log의 block 개수를 리턴하도록 했습니다. 만약, commit이 제대로 실행되지 않았다면 -1을 리턴하도록 했습니다.

# Implement

### [ Multi Indirect ]

### fs.c

```c
static uint
bmap(struct inode *ip, uint bn){
	// ...
	//Double indirect
  if(bn < ND_INDIRECT){ 

    int first_nlink = bn/NINDIRECT; // 현재 bn이 첫번째 indirect block의 몇번째 주소에 있는지
    int second_nlink = bn%NINDIRECT; // 현재 bn이 두번째 indirect block의 몇번째 주소에 있는지
    
    if((addr = ip->D_addr) == 0){
      ip->D_addr = addr = balloc(ip->dev);
    }
    bp1 = bread(ip->dev, addr);
    a = (uint*)bp1->data;
    if((addr = a[first_nlink]) == 0){
      a[first_nlink] = addr = balloc(ip->dev);
      log_write(bp1);
    }
    brelse(bp1);
    bp2 = bread(ip->dev, addr);
    a = (uint*)bp2->data;
    if((addr = a[second_nlink]) == 0){
      a[second_nlink] = addr = balloc(ip->dev);
      log_write(bp2);
    }
    brelse(bp2);
    return addr;
  }
  bn -= ND_INDIRECT;

  // T indirect
  if ( bn < NT_INDIRECT){
    int first_nlink = bn/ND_INDIRECT; // 현재 bn이 첫번째 indirect block의 몇번째 주소에 있는지
    int first_off = bn%ND_INDIRECT; // 현재 bn이 첫번째 indirect block의 몇번째 offset에 있는지
    int second_nlink = first_off/NINDIRECT; // 현재 bn이 두번째 indirect block의 몇번째 주소에 있는지
    int third_nlink = first_off%NINDIRECT; // 현재 bn이 세번째 indirect block의 몇번째 주소에 있는지
    
    if((addr = ip->T_addr) == 0)
      ip->T_addr = addr = balloc(ip->dev);
    bp1 = bread(ip->dev, addr);
    a = (uint*)bp1->data;
    if((addr = a[first_nlink]) == 0){
      a[first_nlink] = addr = balloc(ip->dev);
      log_write(bp1);
    }
    brelse(bp1);
    bp2 = bread(ip->dev, addr);
    a = (uint*)bp2->data;
    if((addr = a[second_nlink]) == 0){
      a[second_nlink] = addr = balloc(ip->dev);
      log_write(bp2);
    }
    brelse(bp2);
    bp3 = bread(ip->dev, addr);
    a = (uint*)bp3->data;
    if((addr = a[third_nlink]) == 0){
      a[third_nlink] = addr = balloc(ip->dev);
      log_write(bp3);
    }
    brelse(bp3);
    return addr;
    
  }
	// ...
}
```

```c
static void
itrunc(struct inode *ip)
{
  //...

 if(ip->D_addr){
    bp = bread(ip->dev, ip->D_addr);
    a = (uint*)bp->data;
    for(j = 0; j < NINDIRECT; j++){
      if(a[j]){
        bp1 = bread(ip->dev, a[j]);
        a = (uint*)bp1->data;
        for(int k = 0; k < NINDIRECT; k++){
          if(a[k])
            bfree(ip->dev, a[k]);
        }
        brelse(bp1);
        bfree(ip->dev, a[j]);
      }
    }
    brelse(bp);
    bfree(ip->dev, ip->D_addr);
    ip->D_addr = 0;
  }

  if(ip->T_addr){
    bp = bread(ip->dev, ip->T_addr);
    a = (uint*)bp->data;
    for(j = 0; j < NINDIRECT; j++){
      if(a[j]){
        bp1 = bread(ip->dev, a[j]);
        a = (uint*)bp1->data;
        for(int k = 0; k < NINDIRECT; k++){
          if(a[k]){
            bp2 = bread(ip->dev, a[k]);
            a = (uint*)bp2->data;
            for(int l = 0; l < NINDIRECT; l++){
              if(a[l])
                bfree(ip->dev, a[l]);
            }
            brelse(bp2);
            bfree(ip->dev, a[k]);
          }
        }
        brelse(bp1);
        bfree(ip->dev, a[j]);
      }
    }
    brelse(bp);
    bfree(ip->dev, ip->T_addr);
    ip->T_addr = 0;
  }
	// ...
}
```

→ 앞서 설명한 대로 바꾼, inode / dinode 구조를 표현하도록 코드를 추가했습니다.

`ilock()`, `iget()`, `iupdate()` : 을 통해 inode / dinode 구조체들에 추가한 값 또한 반영할 수 있도록 했습니다.

→ D_addr / T_addr에 대해서는 `bmap` 에서 block을 indirect하게 표현하는 방법을 추가했습니다.

→ 기존 코드를 참고하여, 파일이 direct, indirect부터 이용해 파일을 관리하도록 했습니다. 만약, 파일이 direct, indirect를 통해 관리할 수 있는 크기를 넘어간다면, 그 이후부터 double indirect, triple indirect를 이용할 수 있도록 했습니다. 처음부터 triple indirect를 이용해 파일을 관리하게 한다면, 작은 파일들에 대해서는 관리할 때에는 너무 많은 overhead가 존재하기 때문에, 더욱 효율적으로 관리하도록 했습니다. ( `#define NDIRECT 10` : 12에서 10으로 변경한 이유입니다. )

### mkfs.c

```c
void
balloc(int used)
{
  //...
  int N_bitmap = used / (BSIZE*8) + 1;
  int x = 0;
  for(x = 0; x < N_bitmap; x++){
    memset(buf, 0xff, BSIZE);
    wsect(sb.bmapstart + x, buf);
  }

  bzero(buf, BSIZE);
  for(i = 0; i < used%(BSIZE*8); i++){
    buf[i/8] = buf[i/8] | (0x1 << (i%8));
  }
  //...
}
```

→ 기존 함수를 참고해 disk를 처음에 관리하기 위한 bmap을 관리하기 위한 block을 더 할당하기 위해 추가했습니다. 

→ 그러나 disk의 크기를 보고 크기에 해당하는 만큼의 bmap block만 할당해 낭비되는 block은 발생하지 않게 했습니다. (`used` : disk의 크기 )

```c
void
iappend(uint inum, void *xp, int n)
{
 //...

  uint D1_indirect[NINDIRECT];
  uint D2_indirect[NINDIRECT];
  //uint D2_indirect[NINDIRECT][NINDIRECT];

  uint T1_indirect[NINDIRECT];
  uint T2_indirect[NINDIRECT];
  uint T3_indirect[NINDIRECT];
  //uint T2_indirect[NINDIRECT][NINDIRECT];  
  //uint T3_indirect[NINDIRECT][NINDIRECT][NINDIRECT];
  
	//...
  while(n > 0){
    //...
    else if(fbn < ND_INDIRECT + NINDIRECT + NDIRECT){
      if(xint(din.D_addr) == 0){
        din.D_addr = xint(freeblock++);
      }
      rsect(xint(din.D_addr), (char*)D1_indirect);
      if(D1_indirect[ (fbn - NDIRECT - NINDIRECT) / NINDIRECT ] == 0){
        D1_indirect[ (fbn - NDIRECT - NINDIRECT) / NINDIRECT ] = xint(freeblock++);
        wsect(xint(din.D_addr), (char*)D1_indirect);
      }
      rsect(xint(D1_indirect[ (fbn - NDIRECT - NINDIRECT) / NINDIRECT ]), (char*)D2_indirect);
      if(D2_indirect[ (fbn - NDIRECT - NINDIRECT) % NINDIRECT ] == 0){
        D2_indirect[ (fbn - NDIRECT - NINDIRECT) % NINDIRECT ] = xint(freeblock++);
        wsect(xint(D1_indirect[ (fbn - NDIRECT - NINDIRECT) / NINDIRECT ]), (char*)D2_indirect);
      }
      x = xint(D2_indirect[ (fbn - NDIRECT - NINDIRECT) % NINDIRECT ]);
    }
    else if(fbn < NT_INDIRECT + ND_INDIRECT + NINDIRECT + NDIRECT){
      if(xint(din.T_addr) == 0){
        din.T_addr = xint(freeblock++);
      }
      rsect(xint(din.T_addr), (char*)T1_indirect);
      if(T1_indirect[ (fbn - NDIRECT - NINDIRECT - ND_INDIRECT) / ND_INDIRECT ] == 0){
        T1_indirect[ (fbn - NDIRECT - NINDIRECT - ND_INDIRECT) / ND_INDIRECT ] = xint(freeblock++);
        wsect(xint(din.T_addr), (char*)T1_indirect);
      }
      rsect(xint(T1_indirect[ (fbn - NDIRECT - NINDIRECT - ND_INDIRECT) / ND_INDIRECT ]), (char*)T2_indirect);
      if(T2_indirect[ ((fbn - NDIRECT - NINDIRECT - ND_INDIRECT) % ND_INDIRECT)/NINDIRECT ] == 0){
        T2_indirect[ ((fbn - NDIRECT - NINDIRECT - ND_INDIRECT) % ND_INDIRECT)/NINDIRECT ] = xint(freeblock++);
        wsect(xint(T1_indirect[ (fbn - NDIRECT - NINDIRECT - ND_INDIRECT) / ND_INDIRECT ]), (char*)T2_indirect);
      }
      rsect(xint(T2_indirect[ ((fbn - NDIRECT - NINDIRECT - ND_INDIRECT) % ND_INDIRECT)/NINDIRECT ]), (char*)T3_indirect);
      if(T3_indirect[ ((fbn - NDIRECT - NINDIRECT - ND_INDIRECT) % ND_INDIRECT) % NINDIRECT ] == 0){
        T3_indirect[ ((fbn - NDIRECT - NINDIRECT - ND_INDIRECT) % ND_INDIRECT) % NINDIRECT ] = xint(freeblock++);
        wsect(xint(T2_indirect[ ((fbn - NDIRECT - NINDIRECT - ND_INDIRECT) % ND_INDIRECT)/NINDIRECT ]), (char*)T3_indirect);
      }
      x = xint(T3_indirect[ ((fbn - NDIRECT - NINDIRECT - ND_INDIRECT) % ND_INDIRECT) % NINDIRECT ]);
    }
    //...
}
```

→ `iappend`함수도 수정하여, 디스크에 있는 big file(14K 보다 큰 파일들)을 관리할 수 있게 했습니다.

→ Ex. 10MB.TXT

### [ Symbolic link ]

### stat.h & fcntl.h

```c
#define T_DIR  1   // Directory
#define T_FILE 2   // File
#define T_DEV  3   // Device
#define T_SYMFILE 4 // Symbolic Link
```

→  inode.type 이 가질 수 있는 type으로 `T_SYMFILE` 을 추가해 symbolic link file일 경우의 type으로 설정했습니다.

```c
#define O_RDONLY  0x000
#define O_WRONLY  0x001
#define O_RDWR    0x002
#define O_CREATE  0x200
#define O_NOLINK  0x010
```

→ file을 열때의 option으로 `O_NOLINK` 를 추가했습니다.

→ 이 option을 열때(`open`)에는 symbolic link file이 original file을 여는 것이 아니라, symbolic file 자체를 볼때 활용했습니다. ( 기존 `stat` 함수를 변형하는데 활용했습니다 )

→ stat을 확인할 때에는 파일 자체를 보는 것이 목표일 것이기 때문에, symbolic link file을 그 자체로 볼 수 있게 하기 위해 설정했습니다.

```c
int
stat(const char *n, struct stat *st)
{
  int fd;
  int r;

  // fd = open(n, O_RDONLY);
  // if(fd < 0)
  //   return -1;
  // r = fstat(fd, st);
  // close(fd);
  // return r;

  fd = open(n, O_NOLINK /*O_RDONLY);//*/);
  if(fd < 0)
    return -1;
  r = fstat(fd, st);
  close(fd);
  return r;
}
```

 

기존의 stat함수에서 open하는 옵션을 `O_NOLINK` 로 바꾸어 stat를 가지고 올때에는 file 자체의 정보를 가져오도록 했습니다.

### sysfile.c

```c
// Create the path new as a link to the same inode as old.
int
sys_symlink(void)
{
  //char name[DIRSIZ];
  char *new, *old;
  //struct inode *ip, *dp;
  struct inode *sym_ip;

  if(argstr(0, &old) < 0 || argstr(1, &new) < 0)
    return -1;

  begin_op();

  if((sym_ip = create(new, T_SYMFILE, 0, 0)) == 0){
    end_op();
    return -1;
  }

  //ilock(sym_ip); - create했을 때는 필요없음
  int old_len = strlen(old);
  writei(sym_ip, (char*)&old_len, 0, sizeof(int));
  writei(sym_ip, old, sizeof(int), old_len+1);

  iupdate(sym_ip);
  iunlockput(sym_ip);

  end_op();

  return 0;

}
```

→ sys_symlink 함수를 추가해 “ ls [-s] [old] [new] “ 명령어가 입력되었을 때에 실행되게 했습니다.

→ 기존 sys_link 함수를 활용해 구현했습니다.

→ 다만, symbolic link file의 inode는 Original file을 direct해야 하기 때문에 inode에 path의 길이와 path 자체를 작성했습니다(`writei`)

```c
int
sys_open(void)
{
  //...
  while(ip -> type == T_SYMFILE && omode != O_NOLINK){
    int path_len = 0;
    char sym_path[255];
    readi(ip, (char*)&path_len, 0, sizeof(int));
    readi(ip, sym_path, sizeof(int), path_len+1);
  
    struct inode * temp_ip;
    temp_ip = ip;
    
    cprintf("symbolic link\n");
    if((ip = namei(sym_path)) == 0){
      cprintf("no Original file(%s) exist\n", sym_path);
      iunlockput(temp_ip);
      end_op();
      return -1;
    }
    iunlockput(temp_ip);
    ilock(ip);
    //is_sym = 1;
  }
	//...
}
```

→ 기존 open 파일에서 ip의 type이 위에서 추가한 `T_SYMFILE` 인 경우에 내가 지금 열려는 파일이 symbolic link file이라고 감지해 inode에서 path의 길이와 이를 이용해 path를 읽습니다(`readi`)

→ 다만, open을 하는 option으로 위에서 추가한 `O_NOLINK`인 경우에만 original file로 direct되어서 original file의 inode를 가지고 오게 했습니다. ( 이와같이 구성한 이유는 위에서 서술했습니다 )

→ symbolic link file의 symbolic link file 또한 구현하기 위해 while문을 통해 확인했습니다

(*바로가기의 바로가기)

→ 또, symbolic link file을 열때에 symbolic link file이 가르키는 Original file이 삭제되었을 경우 "no Original file exist” 이라고 출력하도록 했습니다.

### ln.c

```c
#include "types.h"
#include "stat.h"
#include "user.h"

int
main(int argc, char *argv[])
{
  if(argc != 4){
    printf(2, "Usage: ln [-v] old new(-h or -s)\n");
    exit();
  }
  if(strcmp(argv[1],"-h") == 0){
    if(link(argv[2], argv[3]) < 0)
      printf(2, "link %s %s %s: failed\n", argv[1], argv[2], argv[3]);
  }
  else if(strcmp(argv[1],"-s") == 0){
    printf(1,"symlink\n");
    if(symlink(argv[2], argv[3]) < 0)
      printf(2, "symlink %s %s %s: failed\n", argv[1], argv[2], argv[3]);
  }
  else{
    printf(2, "Usage: ln [-v] old new(-h or -s)\n");
    exit();
  }
  exit();
}
```

→ 기존 `ln.c` 를 참고하여 명령어를 ‘ln [old] [new]’ 를 입력받는것에서 ‘ln [-h] [old] [new]’, ‘ln [-h] [old] [new]’ 두가지 버전을 받을 수 있도록 했습니다. 

→ [-h] 버전은 기존 link를 통해서 [-s] 버전은 새롭게 만든 `symlink` 함수를 통해 구현될 수 있도록 했습니다.

### [ Symbolic link ]

### log.c

```
end_op(void)
{
  int do_commit = 0;

  acquire(&log.lock);
  log.outstanding -= 1;
  if(log.committing)
    panic("log.committing");
  if(log.outstanding == 0){
    do_commit = 1;
    // log.committing = 1;
  } else {
    // begin_op() may be waiting for log space,
    // and decrementing log.outstanding has decreased
    // the amount of reserved space.
    wakeup(&log);
  }
  release(&log.lock);

  
  // log가 가득 차면 commit을 해야함
  if(log.lh.n + (log.outstanding+1)*MAXOPBLOCKS > LOGSIZE && do_commit == 1){
    //cprintf("commit!\n");
    acquire(&log.lock);
    log.committing = 1;
    release(&log.lock);
    sync();
    acquire(&log.lock);
    log.committing = 0;
    wakeup(&log);
    release(&log.lock);
  }
}
```

→ end_op 가 실행될 때, 즉, file 관련된 함수들의 사용이나, file에 관련된 수정등이 끝났을 때입니다.

→ 이 때 만약 log_write를 통해 log에 올라간 block의 수가 

( `log.lh.n + (log.outstanding+1) * MAXOPBLOCKS > LOGSIZE` ) 인 경우에 강제로 `sync()`를 호출해주었습니다. ( dirty인 버퍼가 buffer에 공간을 너무 많이 차지하고 있어 새롭게 공간을 확보해야 하기 때문입니다. )

```c
// fflush the buffer to the disk 
// called at the end of each FS system call.
// called when the buffer is full with dirty 
int 
sync()
{

  int temp_n = log.lh.n;
  commit();
  //cprintf("sync : %d\n", temp_n);
  return temp_n;
}
```

→ `sync()` 함수 자체는 기존에 구현되어 있는 `commit` 을 이용했습니다. 다만, flush 된 버퍼의 개수를 return하기 위해 commit하기 전에 log에 공간을 차지 하는 block의 개수를 리턴하도록 했습니다.

→ `sync()`가 실패하는 경우에는 -1을 리턴하도록 하는 것은 sysfile.c의 `sys_sync()` 함수에 구현했습니다. 

# Result

## <TEST>

### [ Multi Indirect ]

1. disk에서 처음부터 만들어진 bigfile이 잘 실행되는지 확인

![Untitled](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/0f6660c9-c435-477a-9398-80d55c53a9f7)

→ 10MB.txt 파일이 10MB만큼 잘 들어온 것을 확인할 수 있습니다.

→ 이뿐만 아니라, ‘cat 10MB.txt’ 명령어를 이용하는 경우에 파일에 있는 데이터들이 제대로 출력되는 것을 확인할 수 있습니다.

1. mkf_test

testdir 디렉토리를 만들고 안에서 4MB, 8MB, 12MB의 big file을 만들고 읽을 수 있는지를 확인합니다.

![Untitled 1](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/602534ad-1207-4ca6-a980-9d712e7a6127)

→ 4MB, 8MB, 12MB 파일을 잘 만들어지고, 읽으는 것을 볼 수 있습니다.

![Untitled 2](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/d73154c5-fa61-4648-9598-ffca6af3a8c1)

→ 파일이 ls를 통해 잘 읽는 것을 확인할 수 있습니다.

또 sync()를 통해 flush되는 block의 개수를 확인할 수 있습니다. → 규칙성 있는 것으로 보아서는 확실히 남는 block의 개수를 출력하는 것을 확인 할 수 있습니다. ( 4MB당 18개의 block이 남는 것을 볼 수 있습니다. )

```
param.h

#define MAXOPBLOCKS  10  // max # of blocks any FS op writes
#define LOGSIZE      (MAXOPBLOCKS*9)  // max data blocks in on-disk log
#define NBUF         (MAXOPBLOCKS*9)  // size of disk block cache
```

파라미터를 다음과 같이 변경하여 표현했습니다.

### [ Symbolic link ]

1. ln -h testdir/myfile1.txt hardlink → 후에 ls를 입력한 모습

![Untitled 3](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/8c549f72-826f-451a-ad60-75a990ae44e4)

1. ln -s testdir/myfile1.txt symlink → 후에 ls를 입력한 모습

![Untitled 4](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/4d085f98-7f13-40d1-9dd0-458afa0c70f7)

→ 여기서 file의 type이 4로 나오는 이유는 구현에서 symbolic link file의 type은 4로 나오기 때문입니다. ( `T_SYMLINK` )

→ hardlink의 경우에는 

1. f_del testdir/myfile1.txt를 한 경우

→ testdir/myfile.txt 파일을 unlink 시키는 명령어입니다. ( `f_del` 코드를 확인하면 알 수 있습니다. )

![Untitled 5](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/2eba5f92-e361-4b7d-a4a4-1a8a689074d4)

→ testdir 디렉토리에서 myfile1.txt 파일이 삭제된 것을 확인 할 수 있습니다.

![Untitled 6](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/49e37f91-d028-4b5a-b841-1dde120f969c)

→ 그렇지만, myfile1.txt에 대한 hardlink 파일과 symbolic link file는 unlink 되지 않았다는 것을 알 수 있습니다.

 + p.s.

`f_del.c`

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

1. cat hardlink

![Untitled 7](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/03122fcb-5c5c-4391-b4d7-d592377028aa)

→ hardlink 파일을 cat을 실행할 경우 알맞게 출력이 됩니다

1. cat symlink

![Untitled 8](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/2eb978a8-4633-46d2-a6b5-dd874b08fde6)

→ symlink 파일은 cat에 의해 열리면, 오류 문자를 내보냅니다.

+p.s.

`cat.c`

```c
#include "types.h"
#include "stat.h"
#include "user.h"

char buf[512];

void
cat(int fd)
{
  int n;
  int sum = 0;

  while((n = read(fd, buf, sizeof(buf))) > 0) {
    // if (write(1, buf, n) != n) {
    //   printf(1, "cat: write error\n");
    //   exit();
    // }
    sum +=n;
  }
  if(n < 0){
    printf(1, "cat: read error\n");
    exit();
  }
  printf(1, "sum: %d\n", sum);
}

int
main(int argc, char *argv[])
{
  int fd, i;

  if(argc <= 1){
    cat(0);
    exit();
  }

  for(i = 1; i < argc; i++){
    if((fd = open(argv[i], 0)) < 0){
      printf(1, "cat: cannot open %s\n", argv[i]);
      exit();
    }
    cat(fd);
    close(fd);
  }
  exit();
}
```

cat을 통해 파일을 전부 출력하게 되면 시간이 오래 올려, write를 통해 읽어드일 수 있는 size를 출력하는 함수로 변형했습니다. ( 즉, 파일의 크기를 출력합니다. )

### [ Sync ]

1. myfile 의 [ TEST2 without sync() ] 파트 → 후에 재부팅

![Untitled 9](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/f896f6e7-afc2-4a40-908d-887d67a83c33)

→ 처음에는 myfile6.txt 파일이 작성된 것처럼 보입니다.

![Untitled 10](https://github.com/anxkgrns/2023_ELE3021_Operating_System/assets/88487885/a163a9eb-8056-4be5-8ad1-7c9bdaeb968c)

→ 하지만, 재부팅 하는 순간 디스크에는 파일이 반영되지 않는 것을 확인 할 수 있습니다.

→ buffer를 다 채우지 않을 만큼의 데이터를 write하고 sync()를 사용하지 않으면, disk를 `./bootxv6.sh` 를 통해 재부팅하는 순간 기존에는 작성되었다고 판단되었던 myfile6.txt가 디스크에 저장되지 않은 모습을 볼 수 있습니다.

( 기존에는 myfile6.txt 파일이 작성된 것처럼 보인 이유는 xv6는 버퍼를 통해 판단해 buffer에 남아 있어 파일이 있다고 생각했습니다. 하지만, 실제로는 buffer에만 남아있고, disk 메모리로는 flush되지 않은 것을 확인할 수 있습니다. )

# Trouble shooting

---

1. 처음에 dinode의 구조에 D_addr, T_addr를 추가하는 부분에서 `NDIRECT`를 변경해주지 않았더니, assert 부분에서 에러가 나오는 것을 보고, `sizeof(dinode)`가 어떤 값을 나누어야 된다고 인식하고, 변경했습니다. (`NDIRECT` → 10으로 변경)
2. symblic link file을 구현함에 있어, dinode 구조체에 직접적으로 path를 추가하고 코드를 작성한 경우 알 수 없는 에러가 나오고, path[255]짜리를 구조체에 구현할 수 없어 어려움을 겪는 중, readi, writei를 보고 inode 자체에 그냥 path 데이터를 저장하면 될 것이라 생각해 구현할 수 있었습니다.
3. ls 하는 부분에서 symlink와 hardlink의 차이점이 보이지 않고, original file을 삭제할 경우, symlink 파일이 ls 명령어를 통해 관찰되지 않는 것을 확인 할 수 있었습니다. 이를 수정하기 위해 open의 option으로 `O_NOLINK`를 추가해 stat를 확인하는 경우 파일 본연의 inode를 가져와 읽을 수 있도록 했습니다.
4. sync하는 부분에서 sync를 강제로 end_op에서 실행시키게 하기 위해 단순하게 현재 log.lh.n 의 값이 버퍼길이의 최댓값을 넘어가는 경우에만 구현한 결과 degin_op 부분에서 계속해서 log가 sleep에 들어가 제가 원하는 대로 구현이 되지 않는 것을 확인하고, 강제로 sync를 호출하는 부분을 begin_op 코드의 조건들을 보고 구현했습니다.