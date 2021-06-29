## Оглавление
1. [Файловая система](./Основные-структуры#Файловая-система)
   * 🔥 [struct file_system_type](./Основные-структуры#struct-file_system_type)
   * 🔥 [struct super_block](./Основные-структуры#struct-super_block)
   * 🔥 [struct super_operations](./Основные-структуры#struct-super_operations)
   * 🔥 [struct struct inode](./Основные-структуры#struct-inode)
   * 🔥 [struct inode_operations](./Основные-структуры#struct-inode_operations)
   * 🔥 [struct dentry](./Основные-структуры#struct-dentry)
   * 🔥 [struct dentry_operations](./Основные-структуры#struct-dentry_operations)
   * 🔥 [struct file](./Основные-структуры#struct-file)
   * 🔥 [struct file_operations](./Основные-структуры#struct-file_operations)
   * 🔥 [FILE](./Основные-структуры#FILE)
   * [struct vfsmount](./Основные-структуры#struct-vfsmount)
   * [struct fs_struct](./Основные-структуры#struct-fs_struct) 
   * [struct files_struct](./Основные-структуры#struct-files_struct)
   * [struct fdtable](./Основные-структуры#struct-fdtable)
   * [struct path](./Основные-структуры#struct-path)
1. [Процесс](./Основные-структуры#Процесс)
   * [struct task_struct](./Основные-структуры#struct-task_struct)

1. [Сокеты](./Основные-структуры#Сокеты)
   * [struct sockaddr](./Основные-структуры#struct-sockaddr)
   * [struct sockaddr_un](./Основные-структуры#struct-sockaddr_un)
   * [struct sockaddr_in](./Основные-структуры#struct-sockaddr_in)
   * [struct in_addr](./Основные-структуры#struct-in_addr)

1. [Прерывания](./Основные-структуры#Прерывания)
   * [struct softirq_action](./Основные-структуры#struct-softirq_action)
   * [struct tasklet_struct](./Основные-структуры#struct-tasklet_struct)
   * [struct workqueue_struct](./Основные-структуры#struct-workqueue_struct)
   * [struct work_struct](./Основные-структуры#struct-work_struct)
   * [struct delayed_work](./Основные-структуры#struct-delayed_work)
   * [struct pool_workqueue](./Основные-структуры#struct-pool_workqueue)
   * [struct worker_pool](./Основные-структуры#struct-worker_pool)
   * [struct worker](./Основные-структуры#struct-worker)
   * [struct workqueue_attrs](./Основные-структуры#struct-workqueue_attrs)

1. [Драйвера](./Основные-структуры#Драйвера)
   * [struct stat](./Основные-структуры#struct-stat)
   * [struct statx](./Основные-структуры#struct-statx)
   * [struct device](./Основные-структуры#struct-device)
   * [struct class](./Основные-структуры#struct-class)
   * [struct device_driver](./Основные-структуры#struct-device_driver)
   * [struct cdev](./Основные-структуры#struct-cdev)
   * [struct block_device](./Основные-структуры#struct-block_device)
   * [struct block_device_operations](./Основные-структуры#struct-block_device_operations)
   * [struct usb_driver](./Основные-структуры#struct-usb_driver)
   * [struct usb_device_id](./Основные-структуры#struct-usb_device_id)

1. [Вспомогательные структуры](./Основные-структуры#Вспомогательные-структуры)
   * [struct list_head](./Основные-структуры#struct-list_head)
   * [struct hlist_head](./Основные-структуры#struct-hlist_head)
   * [struct qstr](./Основные-структуры#struct-qstr)
***

# Файловая система

## struct [file_system_type](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/fs.h#L2218)
Определяет тип файловой системы
```c
    const char *name;                           // Имя файловой системы
    int fs_flags;                               // Флаги ФС (представлены ниже)
    #define FS_REQUIRES_DEV             1
    #define FS_BINARY_MOUNTDATA         2
    #define FS_HAS_SUBTYPE		4
    #define FS_USERNS_MOUNT		8	/* Can be mounted by userns root */
    #define FS_DISALLOW_NOTIFY_PERM	16	/* Disable fanotify permission events */
    ...

    struct dentry *(*mount)(struct file_system_type *, int, const char  *, void *); // Вызывается при монтировании ФС
    void (*kill_sb)(struct super_block*);       // Вызывается при отмонтировании ФС
    struct module *owner;                       // для организации счётчика ссылок на модуль (чтобы нельзя было выгрузить модуль при смонтированной ФС)
    struct file_system_type * next;             // односвязный список (?)
    struct hlist_head fs_super;                 // связный список (?)
    ...
```

## struct [super_block](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/fs.h#L1425)
Суперблок
```c
struct super_block 
{
    struct list_head s_list;                // двусвязный список всех суперблоков
    dev_t s_dev;                            // информация об устройстве, на котором находится файловая система 
    unsigned char s_block_size_bits;        // размер блока в битах
    unsigned long s_block_size;             // размер блока в байтах
    loff_t s_maxbytes;                      // максимально возможный размер файла
    struct file_system_types *s_type;       // тип файловой системы
    const struct super_operations *s_op;    // операции определенные на суперблоке
    ...                                     
    unsigned long s_flags;                  // флаги монтирования
    ...
    unsigned long s_magic;                  // магическое число для доступа к суперблоку
    struct dentry *s_root;                  // точка монтирования 
    ...
    int s_count;                            // счетчик ссылок на суперблок 
    struct list_head s_mounts;              // список монтирований 
    struct block_device *s_bdev;            // связанное блочное устройство
    char s_id[32];                          // символьное имя 
    ...
    fmode_t s_mode;                         // права доступа для монтирования
    ...
    const struct dentry_operations *s_d_op; // операции над структурой dentry 
    ...
    struct list_head s_inodes;              // двусвязный список всех inode'ов
    ...
}
```

## struct [super_operations](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/fs.h#L1943)
Операции определённые на суперблоке
```c
struct super_operations
{
    struct inode *(*alloc_inode)(struct super_block *sb); // создать и инициализировать новый объект inode
    void (*destroy_inode)(struct inode *);                // удалить объект inode
    void (*dirty_inode)(struct inode *, int flags);       // вызывается при изменении inode
    int (* write_inode)(struct inode *, struct writeback_control * wbc); // записать inode на диск
    int (* drop_inode)(struct inode *);                   // вызывается, когда исчезает последняя ссылка на inode (обычно NULL -> удаляется inode)
    void (* put_super)(struct super_block *);             // вызывается при размонтировании VFS для освобождения указанного суперблока
    int(* sync_fs)(struct super_block *sb, int wait);     // Синхронизирует метаданные фс с данным на диске синхронно или асинхронно
    ...
    int (* statfs)(struct dentry, struct kstatfs *);      //  Вызывается для статистики ФС
    int (*remount_fs)(struct super_block, int *, char *); // Вызывается когда ФС монтируется с другими параметрами монтирования
    int (*umount_begin)(struct super_block *);            // Вызывается при прерывании монтирования
}
```

## struct [inode](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/fs.h#L628)
Ядренный inode (дескриптор файла)
```c
struct inode
{
    umode_t i_mode;            // права доступа
    unsigned short i_opflags;  // 
    kuid_t i_uid;              // идентификатор пользователя-владельца
    kgid_t i_gid;              // идентификатор группы-владельца
    unsigned int i_flags;      // флаги файловой системы
    ...
    const struct inode_operations *i_op; // операции определённые на inode
    struct super_block *i_sb;        // связанный суперблок, т.к. он хранит информацию об inode данной смонтированной файловой системы
    struct address_space *i_mapping; // адресное пространство
    ...
    unsigned long i_ino; // номер индекса
    union
    {
        const unsigned int i_nlink;
        unsigned int _i_nlink;
    };                        // счётчик хардлинков
    dev_t i_rdev;             // идентификатор физ устр-ва на котором находиться файл
    loff_t i_size;            // размер файла в байтах
    struct timespec i_atime;  // время последнего доступа к файлу
    struct timespec i_mtime;  // время последнего изменения файла
    struct timespec i_ctime;  // время изменения inode
    ...
    unsigned int i_blkbits;   // размер блока в битах
    ...
    blkcnt_t i_blocks;        // размер файла в блоках
    ...
    struct hlist_node i_hash; //
    struct list_head i_io_list; //
    ...
    struct list_head i_lru; // inode LRU list. LRU используется для inode. Если открыли файл, то очень вероятно что вы будете работать с этим файлом. //
    ...
    union{
	struct hlist_head i_dentry;
	struct rcu_head i_rcu;
    };
    ...
    atomic_t i_count;                    // счётчик ссылок
    ...
    atomic_t i_writecount;               // счётчик исп-я для записи
    ... 
    count struct file_operations *i_fop; // файловые операции
    struct address_space i_data;         // адресное пространство устройства
    struct list_head i_devices;          // список блочных устройств
    union
    {
        struct pipe_inode_info *i_pipe; // информация о pipe
        struct block_device *i_bdev;    // драйвер блочного устройства
        struct cdev *i_cdev;            // драйвер символьного устройства
        char *i_link;                   // информация о softlink
	unsigned i_dir_seq;             // // информация о каталоге (?)
    };
    ...
    void *i_private; /* fs or device private pointer */
}
```

## struct [inode_operations](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/fs.h#L1864)
Операции определённые на inode
```c
struct inode_operations
{
	// ?
	struct dentry *(*lookup)(struct inode*, struct dentry*, unsignes int);
	...
	int(*permission)(struct inode*, int); // проверка прав доступа
	...
	// создание hardlink
	int (*link)(struct dentry*, struct inode*, struct dentry*);
	...
        // создание softlink
	int (*symlink)(struct inode*, struct dentry*, const char*);
	...
	// создание директории
	int (*mkdir)(struct inode*, struct dentry*, umode_t);
	...
}
```

## struct [dentry](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/dcache.h#L89)
Компонент пути к файлу
```c
struct dentry
{
        atomic_t d_count;     /* счетчик использования */
	unsigned int d_flags; /* флаги элемента каталога */
	...
	struct hlist_bl_node d_hash; /* lookup hash list */
	struct dentry *d_parent /* объект dentry родительского каталога */
	struct qstr d_name; /* имя dentry, qstr = quick string (строка + метаданные (length and hash)*/
	struct inode *d_inode; /* соответствующий файловый дескриптор */
	unsigned char d_iname[DNAME_INLINE_LEN]; /* короткое имя dentry */
	...
	const struct dentry_operations *d_op;   /* операции над dentry */
	struct super_block *d_sb;  /* связанный суперблок */
	struct list_head d_child;  /* двусвязный список детей родительского экземпляра */
	struct list_head d_subdirs; /* двусвязный список подкаталогов */
	...
}
```

## struct [dentry_operations](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/dcache.h#L135)
Операции определённые на dentry
```c
struct dentry_operations
{
	/* определяет является ли указанный объект элемента каталога действительным. VFS вызывает эту функцию когда она пытается использовать объект dentry из кеша(d_cache). Для большинства файловых систем этот метод установлен в null, т.к. denty которые находятся в кеше всегда действительны. Почему? Потому что LRU. */
	/*Обратное утверждение является истинным для сетевых файловых систем, когда кеш хранится на одной машине, а файлы на другой */
	int(*d_revalidate)(struct dentry*, unsigned int);

	...

	/* Создаёт значение хеш-ключа для указанного объекта dentry, Эта функция вызывается vfs когда выполняется объекта dentry в hash - таблицу. */
	int(*d_hash)(const struct dentry*, struct qstr*);

	// Сравнение двух имён файлов
	int(*d_compare)(const struct dentry*, unsigned int, const char*, const struct qstr*)

	// вызывается vfs когда количество ссылок на dentry становится равным 0
	int (*d_delete)(const struct dentry*);

        // инициализировать dentry
	int(*d_init)(struct dentry*);

	/* Вызывается, когда объект dentry становитcя негативным, то есть он потерял свой inode. В результате VFS вызывает input чтобы освободить соответствующий объект inode.*/
	int (*d_iput)(struct dentry*, struct inode*);
        ...
}
```

## struct [file](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/fs.h#L936)
Описывает открытый файл
```c
struct file
{
   union {
       struct list_head fu_list;
       struct rcu_head 	fu_rcuhead;
   } f_u;
   struct path f_path;      // путь к файлу (?)
   struct inode *f_inode;   // inode соответствующего открытого файла  
   const struct file_operations *f_op; // операции, определённые на файле
   
   spinlock_t f_lock; // средство взаимоисключения. Предлагает свои spinlock`и 
   ...
   atomic_long_t f_count;   // количество открытых файловых дескрипторов процесса, указывающих на файл
   unsigned int f_flags;    // флаги файла
   fmode_t f_mode;          // режим доступа (чтение / запись)
   struct mutex	f_pos_lock; // мьютекс для организации взаимоисключения в\д с f_pos 
   loff_t f_pos;            // текущая позиция чтения или записи.
   ...
   void	*private_data;      // специфичная информация для драйвера
}
```

## struct [file_operations](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/fs.h#L1822)
Операции определённые на открытом файле.
```c
struct file_operations
{
   struct module *owner; // модуль-владелец файла (для организации счётчика ссылок)
   ...
   ssize_t (*read) (struct file *, char __user *, size_t, loff_t *);        // чтение
   ssize_t (*write) (struct file *, const char __user *, size_t, loff_t *); // запись
   ...
   int (*open) (struct inode *, struct file *);   // открытие
   int (*flush) (struct file *, fl_owner_t id);   // принудительная запись на диск
   int (*release) (struct inode *, struct file *) // закрытие
   ... 
}
```

## [FILE](https://www.cyberforum.ru/cpp-beginners/thread344039.html)
Описывает буферизованный ввод/вывод открытого файла

Самое важные поля:
1. int _fileno; // индекс файлового дескриптора в таблице открытых файловых дескрипторов процесса.
1. char* _IO_buf_base; /* Start of reserve area. */
1. char* _IO_buf_end;	/* End of reserve area. */
```c
typedef struct _IO_FILE FILE;

struct _IO_FILE 
{
   int _flags;		/* High-order word is _IO_MAGIC; rest is flags. */
#define _IO_file_flags _flags

   /* The following pointers correspond to the C++ streambuf protocol. */
   /* Note:  Tk uses the _IO_read_ptr and _IO_read_end fields directly. */
   char* _IO_read_ptr;	/* Current read pointer */
   char* _IO_read_end;	/* End of get area. */
   char* _IO_read_base;	/* Start of putback+get area. */
   char* _IO_write_base;	/* Start of put area. */
   char* _IO_write_ptr;	/* Current put pointer. */
   char* _IO_write_end;	/* End of put area. */
   char* _IO_buf_base;	/* Start of reserve area. */
   char* _IO_buf_end;	/* End of reserve area. */
   /* The following fields are used to support backing up and undo. */
   char *_IO_save_base; /* Pointer to start of non-current get area. */
   char *_IO_backup_base;  /* Pointer to first valid character of backup area */
   char *_IO_save_end; /* Pointer to end of non-current get area. */

   struct _IO_marker *_markers;

   struct _IO_FILE *_chain;

   int _fileno;
#if 0
   int _blksize;
#else
   int _flags2;
#endif
   _IO_off_t _old_offset; /* This used to be _offset but it's too small.  */

#define __HAVE_COLUMN /* temporary */
   /* 1+column number of pbase(); 0 is unknown. */
   unsigned short _cur_column;
   signed char _vtable_offset;
   char _shortbuf[1];

   /*  char* _save_gptr;  char* _save_egptr; */

   _IO_lock_t *_lock;
#ifdef _IO_USE_OLD_IO_FILE
};

struct _IO_FILE_complete
{
   struct _IO_FILE _file;
#endif
#if defined _G_IO_IO_FILE_VERSION && _G_IO_IO_FILE_VERSION == 0x20001
   _IO_off64_t _offset;
# if defined _LIBC || defined _GLIBCPP_USE_WCHAR_T
   /* Wide character stream stuff.  */
   struct _IO_codecvt *_codecvt;
   struct _IO_wide_data *_wide_data;
   struct _IO_FILE *_freeres_list;
   void *_freeres_buf;
# else
   void *__pad1;
   void *__pad2;
   void *__pad3;
   void *__pad4;
# endif
   size_t __pad5;
   int _mode;
   /* Make sure we don't get into trouble again.  */
   char _unused2[15 * sizeof (int) - 4 * sizeof (void *) - sizeof (size_t)];
#endif
};
```

## struct [vfsmount](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/mount.h#L68)
Конкретный экземпляр смонтированной ФС.
```c
struct vfsmount
{
    struct dentry *mnt_root;   // указатель на корневой каталог ФС
    struct superblock *mnt_sb; // указатель на суперблок данной монтируемой ФС
    int mnt_flags;             // флаги монтирования.
} __randomize_logout;          // рандомизировать порядок полей (защита от хакерских атак)
```

## struct [fs_struct](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/fs_struct.h#L9)
Информация о файловой системе (процесса) 
```c
struct fs_struct
{
  int users;
  spinlock lock; // средство взаимоисключения
  seqcount_t seq;
  int umask;
  int in_exec;
  struct path root,  pwd; //pwd текущий каталог фс, в который лежал запущенный на выполнение файл.
}
```

## struct [files_struct](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/fdtable.h#L48)
Информация об открытых файлах (процесса)
```c
struct files_struct
{
   atomic_t count; // счетчик использования структуры.
   ...
   // дескриптор открытого файла процесса. 
   // Но каждый процесс имеет собственную таблицу открытых файлов.
   // Но в системе существует и единственная таблица открытых файлов и эта структура struct file.
   struct fdtable fdtab; 
   ...
   unsigned int next_fd; // следующий свободный файловый дескриптор.
   unsigned long close_on_exec_init[1]; // число файлов которые должны быть закрыты exec-ом
   unsigned long open_fds_init[1];      // число открытых файлов
   ...

   /* NR_OPEN_DEFAULT = 64, но процесс может открыть 256 файлов, поэтому
    * если больше 64х, то создаётся такой же массив.
    * В элементе находится указатель на дескриптор открытого файла в таблице открытых файлов.
    * Каждый файл таблицы файловый системы имеет дескриптор. */
   struct file __rcu *fd_array [NR_OPEN_DEFAULT];  
}
```

## struct [fdtable](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/fdtable.h#L26)
```c
struct fdtable {
   unsigned int max_fds;
   struct file __rcu **fd;      /* current fd array */
   unsigned long *close_on_exec; // дескрипторы, который должны закрываться при вызове exec
   unsigned long *open_fds;      // указатель на массив открытых файлов
   ...
   struct rcu_head rcu;
};
```

## struct [path](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/path.h#L8)
```c
struct path
{
   struct vfsmount *mnt;
   struct dentry *dentry;
}
```

## struct [task_struct](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/sched.h#L624)
```c
struct task_struct
{
   struct thread_info thread_info; // информация о потоках
   /* -1 unrunnable, 0 runnable, >0 stopped: */   
   volatile long state;
   ...
   /* Per task flags (PF_*), defined further below: */
   unsigned int	flags;
   ...
   int prio; // информация о приоритете
   ...
   /* информация о выделенной памяти, как о виртуальной так и физической */
   struct mm_struct		*mm;
   struct mm_struct		*active_mm;
   ...
   /* The signal sent when the parent dies: */
   int pdeath_signal;
   ...
   pid_t				pid;
   /* Real parent process: */
   struct task_struct __rcu	*real_parent;

   /* Recipient of SIGCHLD, wait4() reports: */
   struct task_struct __rcu	*parent;

   /* Children/sibling form the list of natural children: */
   struct list_head		children;
   struct list_head		sibling;
   struct task_struct		*group_leader;


   /* File system information */
   // Почему процесс имеет указатель на структуру которой содержит информацию о фс.
   // Потому что процесс не всю жизнь был процессом, до этого он был файлом. 
   struct fs_struct;

   /* Open file information */
   // Описывает открытые файлы процесса. 
   // Каждый процесс имеет собственную таблицу открытых файлов.
   struct files_struct;

   /* Namespaces */
   // Используются для изолирования инфы о процессе от системы
   struct nsproxy *nsproxy; 
  ...
};

/*
 * A structure to contain pointers to all per-process
 * namespaces - fs (mount), uts, network, sysvipc, etc.
 *
 * The pid namespace is an exception -- it's accessed using
 * task_active_pid_ns.  The pid namespace here is the
 * namespace that children will use.
 *
 * 'count' is the number of tasks holding a reference.
 * The count for each namespace, then, will be the number
 * of nsproxies pointing to it, not the number of tasks.
 *
 * The nsproxy is shared by tasks which share all namespaces.
 * As soon as a single namespace is cloned or unshared, the
 * nsproxy is copied.
 */
struct nsproxy {
	atomic_t count;
	struct uts_namespace *uts_ns;
	struct ipc_namespace *ipc_ns;
	struct mnt_namespace *mnt_ns;
	struct pid_namespace *pid_ns_for_children;
	struct net 	     *net_ns;
	struct cgroup_namespace *cgroup_ns;
};

/*
 * the namespaces access rules are:
 *
 *  1. only current task is allowed to change tsk->nsproxy pointer or
 *     any pointer on the nsproxy itself.  Current must hold the task_lock
 *     when changing tsk->nsproxy.
 *
 *  2. when accessing (i.e. reading) current task's namespaces - no
 *     precautions should be taken - just dereference the pointers
 *
 *  3. the access to other task namespaces is performed like this
 *     task_lock(task);
 *     nsproxy = task->nsproxy;
 *     if (nsproxy != NULL) {
 *             / *
 *               * work with the namespaces here
 *               * e.g. get the reference on one of them
 *               * /
 *     } / *
 *         * NULL task->nsproxy means that this task is
 *         * almost dead (zombie)
 *         * /
 *     task_unlock(task);
 *
 */
```

# Сокеты
## struct [sockaddr](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/socket.h#L31)
Адрес сокета
```c
typedef unsigned short __kernel_sa_family_t;
typedef __kernel_sa_family_t	sa_family_t;

struct sockaddr {
	sa_family_t	sa_family;	/* address family, AF_xxx	*/
	char		sa_data[14];	/* 14 bytes of protocol address	*/
};
```
Поддерживаемые типы адреса:
```c
/* Supported address families. */
#define AF_UNIX		1	/* Unix domain sockets 		*/
#define AF_LOCAL	1	/* POSIX name for AF_UNIX	*/
#define AF_INET		2	/* Internet IP Protocol 	*/
#define AF_AX25		3	/* Amateur Radio AX.25 		*/
#define AF_IPX		4	/* Novell IPX 			*/
#define AF_INET6	10	/* IP version 6			*/
```

## struct [sockaddr_un](https://elixir.bootlin.com/linux/v5.4.44/source/include/uapi/linux/un.h#L9)
```c
#define UNIX_PATH_MAX	108

struct sockaddr_un {
	__kernel_sa_family_t sun_family; /* AF_UNIX */
	char sun_path[UNIX_PATH_MAX];	/* pathname */
};
```

## struct [sockaddr_in](https://elixir.bootlin.com/linux/v5.4.44/source/include/uapi/linux/in.h#L232)
```c
/* Structure describing an Internet (IP) socket address. */
struct sockaddr_in {
  __kernel_sa_family_t	sin_family;	/* Address family		*/
  __be16		sin_port;	/* Port number			*/
  struct in_addr	sin_addr;	/* Internet address		*/
  ...
};
```

## struct [in_addr](https://elixir.bootlin.com/linux/v5.4.44/source/include/uapi/linux/in.h#L85)
```c
typedef __u32 __bitwise __be32;

/* Internet address. */
struct in_addr {
	__be32	s_addr;
};
```


# Прерывания

## struct [softirq_action](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/interrupt.h#L541)
Структура описывающая softirq.
```c
struct softirq_action
{
	/* функция, которая должна выполняться */
	void(*action)(struct softirq_action*);
};
```
в [<kernel/softirq.c>](https://elixir.bootlin.com/linux/v5.4.44/source/kernel/softirq.c#L55) определен массив из 32х экземпляров структуры softirq_action
```c
static struct softirq_action softirq_vec[NR_SOFTIRQS];

const char * const softirq_to_name[NR_SOFTIRQS] = {
	"HI",       // (0) высокоприоритетный softirq
        "TIMER",    // (1) таймер
	"NET_TX",   // (2) отправка сетевых пакетов
	"NET_RX",   // (3) приём сетевых пакетов
	"BLOCK",    // (4) блочное устройство
	"IRQ_POLL", // (5) ?
	"TASKLET",  // (6) тасклеты
	"SCHED",    // (7) планировщик
	"HRTIMER",  // (8) не используется (сохраняется для совместимости)
	"RCU"       // (9) rcu
};
```

## struct [tasklet_struct](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/interrupt.h#L592)
Структура описывающая тасклет.
```c
/* Tasklets --- multithreaded analogue of BHs.

   Main feature differing them of generic softirqs: tasklet
   is running only on one CPU simultaneously.

   Main feature differing them of BHs: different tasklets
   may be run simultaneously on different CPUs.

   Properties:
   * If tasklet_schedule() is called, then tasklet is guaranteed
     to be executed on some cpu at least once after this.
   * If the tasklet is already scheduled, but its execution is still not
     started, it will be executed only once.
   * If this tasklet is already running on another CPU (or schedule is called
     from tasklet itself), it is rescheduled for later.
   * Tasklet is strictly serialized wrt itself, but not
     wrt another tasklets. If client needs some intertask synchronization,
     he makes it with spinlocks.
 */
struct tasklet_struct
{
	struct tasklet_struct *next;
	unsigned long state;
	atomic_t count;
	void (*func)(unsigned long);
	unsigned long data;
};
```
## struct [workqueue_struct](https://elixir.bootlin.com/linux/v5.4.44/source/kernel/workqueue.c#L238)
Структура очереди работ
```c
/*
 * Structure fields follow one of the following exclusion rules.
 *
 * I: Modifiable by initialization/destruction paths and read-only for
 *    everyone else.
 *
 * P: Preemption protected.  Disabling preemption is enough and should
 *    only be modified and accessed from the local cpu.
 *
 * L: pool->lock protected.  Access with pool->lock held.
 *
 * X: During normal operation, modification requires pool->lock and should
 *    be done only from local cpu.  Either disabling preemption on local
 *    cpu or grabbing pool->lock is enough for read access.  If
 *    POOL_DISASSOCIATED is set, it's identical to L.
 *
 * A: wq_pool_attach_mutex protected.
 *
 * PL: wq_pool_mutex protected.
 *
 * PR: wq_pool_mutex protected for writes.  RCU protected for reads.
 *
 * PW: wq_pool_mutex and wq->mutex protected for writes.  Either for reads.
 *
 * PWR: wq_pool_mutex and wq->mutex protected for writes.  Either or
 *      RCU for reads.
 *
 * WQ: wq->mutex protected.
 *
 * WR: wq->mutex protected for writes.  RCU protected for reads.
 *
 * MD: wq_mayday_lock protected.
 */

/*
 * The externally visible workqueue.  It relays the issued work items to
 * the appropriate worker_pool through its pool_workqueues.
 */
struct workqueue_struct {
	struct list_head	pwqs;		/* WR: all pwqs of this wq */
	struct list_head	list;		/* PR: list of all workqueues */
        ...
	struct pool_workqueue	*dfl_pwq;	/* PW: only for unbound wqs */
        ...
	struct pool_workqueue __percpu *cpu_pwqs; /* I: per-cpu pwqs */
        ...
};
```
## struct [work_struct](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/workqueue.h#L102)
Структура работы
```c
typedef void (*work_func_t)(struct work_struct *work);

struct work_struct {
	atomic_long_t data;
	struct list_head entry;
	work_func_t func;
#ifdef CONFIG_LOCKDEP
	struct lockdep_map lockdep_map;
#endif
};
```

## struct [delayed_work](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/workqueue.h#L115)
Структура отложенной работы
```c
struct delayed_work {
	struct work_struct work;
	struct timer_list timer;

	/* target workqueue and CPU ->timer uses to queue ->work */
	struct workqueue_struct *wq;
	int cpu;
};
```

## struct [pool_workqueue](https://elixir.bootlin.com/linux/v5.4.44/source/kernel/workqueue.c#L199)
Пул очередей работ
```c
struct pool_workqueue {
	struct worker_pool	*pool;		/* I: the associated pool */
	struct workqueue_struct *wq;		/* I: the owning workqueue */
        ...
	struct list_head	pwqs_node;	/* WR: node on wq->pwqs */
        ...
};
```

## struct [worker_pool](https://elixir.bootlin.com/linux/v5.4.44/source/kernel/workqueue.c#L147)
Пул работников
```c
struct worker_pool {
	struct list_head	worklist;	/* L: list of pending works */
        ...
	struct list_head	workers;	/* A: attached workers */
	...
	struct workqueue_attrs	*attrs;		/* I: worker attributes */
};
```

## struct [worker](https://elixir.bootlin.com/linux/v5.4.44/source/kernel/workqueue_internal.h#L24)
Работник 
```c
struct worker {
        ...
	/* из лекции:
         * если работник из высокоприоритетной очереди, то задача выполняется в thread:kworker/o:xH
         * иначе задача выполняется в thread:kworker/o:x, где x номер работника */
	struct task_struct	*task;		/* I: worker task */
	struct list_head	node;		/* A: anchored at pool->workers */
						/* A: runs through worker->node */
        ...
};
```

## struct [workqueue_attrs](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/workqueue.h#L137)
Атрибуты очереди работ
```c
struct workqueue_attrs {
	int nice; // nice level
	cpumask_var_t cpumask; // allowed CPUs
        ...
};
```

# Драйвера
## struct [stat](https://elixir.bootlin.com/linux/v5.4.44/source/include/uapi/asm-generic/stat.h#L24)
```c
struct stat {
	unsigned long	st_dev;		/* Device.  */
	unsigned long	st_ino;		/* File serial number.  */
        ...
	unsigned long	st_rdev;	/* Device number, if device.  */
        ...
};
```

## struct [statx](https://elixir.bootlin.com/linux/v5.4.44/source/include/uapi/linux/stat.h#L99)
```c
struct statx {
        ...
        // если этот файл представляет устройство, тогда следующие два поля содержат идентификатор устройства
	__u32	stx_rdev_major;	/* Device ID of special file [if bdev/cdev] */
	__u32	stx_rdev_minor;
       
        // идентификатор устройства содержащий файловую систему в которой располагаются файлы
	__u32	stx_dev_major;	/* ID of device containing file [uncond] */
	__u32	stx_dev_minor;
};
```
## struct [device](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/device.h#L1229)
```c
struct device {
	struct device		*parent;
        ...
	const char		*init_name; /* первоначальное имя устройства */
	const struct device_type *type; // структура для описания типа устройства, содержит специфическую информацию для типа

	struct bus_type	*bus;		/* type of bus device is on */
	struct device_driver *driver;	/* which driver has allocated this device */ // драйвер который описывает данное устройство
        ...
#ifdef CONFIG_NUMA // NUMA - Not Uniform Memory Access (неравномерный доступ к памяти)
        // схема организации памяти в мультипроцессорных системах,
        // когда время доступа к памяти определяется ее расположением по отношению к процессору
	int		numa_node;	/* NUMA node this device is close to */
#endif
        ...
        // dma - direct memory access 
        // устройство может записывать в оперативную память и читать из нее, минуя регистры процессора.
        // Процессорное время используется эффективно. Для этого в состав системы входят разные контроллеры DMA. 
        // Фактически отдельные устройства могут содержать свой контроллер dma. (dma полей больше)
	const struct dma_map_ops *dma_ops;
	struct device_dma_parameters *dma_parms;
	struct list_head	dma_pools;	/* dma pools (if dma'ble) */
        ...
	struct class		*class; // устройство относится к определенному классу.
	void	(*release)(struct device *dev); // освобождение системы от данного устройства
};
```
## struct [class](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/device.h#L573)
```c
struct class {
	const char		*name;
	struct module		*owner;
        ...
};
```

## struct [device_driver](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/device.h#L368)
```c
struct device_driver {
	const char		*name;
	struct bus_type		*bus;

	struct module		*owner;
	const char		*mod_name;	/* used for built-in modules */
        
        ...
        // Место с которого начинается выполнение драйвера. 
        // Она вызывается чтобы запросить существование конкретного устройства. 
        // При этом если драйвер может работать с вызываемы устройством и устройство готово, то будет возвращен 0.
	int (*probe) (struct device *dev);
        // функция вызывается для удаления устройства из системы и разорвать связь между устройством и его драйвером.
        // Suspend вызывается для того чтобы перевести устройство в режим сна. 
        // Resume для того чтобы вывести его из этого состояния.
	int (*remove) (struct device *dev);
	void (*shutdown) (struct device *dev);
	int (*suspend) (struct device *dev); // перевод устройства в режим сна
	int (*resume) (struct device *dev);  // вывод устройства из режима сна
        ... 
};
```

## struct [cdev](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/cdev.h#L14)
```c
struct cdev {
	struct kobject kobj;
	struct module *owner;
	const struct file_operations *ops;
	struct list_head list;
	dev_t dev;
	unsigned int count;
} __randomize_layout;
```

## struct [block_device](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/fs.h#L473)
```c
struct block_device {
	struct inode *		bd_inode;
	struct super_block *	bd_super;
	...
	unsigned		bd_block_size;
	u8			bd_partno;
	...
	struct gendisk *	bd_disk;
	struct request_queue *  bd_queue;
};
```
## struct [block_device_operations](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/blkdev.h#L1696)
```c
struct block_device_operations {
	struct module *owner;

	int (*open) (struct block_device *, fmode_t);
	void (*release) (struct gendisk *, fmode_t);

	int (*ioctl) (struct block_device *, fmode_t, unsigned, unsigned long);
	int (*compat_ioctl) (struct block_device *, fmode_t, unsigned, unsigned long);
        ...
};
```

## struct [usb_driver](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/usb.h#L1183)
```c
struct usb_driver {
	const char *name;

        // функция проб для usb драйверов прежде всего определена для интерфейса.
        // prob используется для определения что устройство доступно и данная структура предназначена для работы именно с этим устройством
	int (*probe) (struct usb_interface *intf,
		      const struct usb_device_id *id);

	void (*disconnect) (struct usb_interface *intf);
        ...
	const struct usb_device_id *id_table;
};
```
## struct [usb_device_id](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/mod_devicetable.h#L121)
```c
/*
 * Device table entry for "new style" table-driven USB drivers.
 * User mode code can read these tables to choose which modules to load.
 * Declare the table as a MODULE_DEVICE_TABLE.
 *
 * A probe() parameter will point to a matching entry from this table.
 * Use the driver_info field for each match to hold information tied
 * to that match:  device quirks, etc.
 *
 * Terminate the driver's table with an all-zeroes entry.
 * Use the flag values to control which fields are compared.
 */

/**
 * struct usb_device_id - identifies USB devices for probing and hotplugging
 * @match_flags: Bit mask controlling which of the other fields are used to
 *	match against new devices. Any field except for driver_info may be
 *	used, although some only make sense in conjunction with other fields.
 *	This is usually set by a USB_DEVICE_*() macro, which sets all
 *	other fields in this structure except for driver_info.
 * @idVendor: USB vendor ID for a device; numbers are assigned
 *	by the USB forum to its members.
 * @idProduct: Vendor-assigned product ID.
 * @bcdDevice_lo: Low end of range of vendor-assigned product version numbers.
 *	This is also used to identify individual product versions, for
 *	a range consisting of a single device.
 * @bcdDevice_hi: High end of version number range.  The range of product
 *	versions is inclusive.
 * @bDeviceClass: Class of device; numbers are assigned
 *	by the USB forum.  Products may choose to implement classes,
 *	or be vendor-specific.  Device classes specify behavior of all
 *	the interfaces on a device.
 * @bDeviceSubClass: Subclass of device; associated with bDeviceClass.
 * @bDeviceProtocol: Protocol of device; associated with bDeviceClass.
 * @bInterfaceClass: Class of interface; numbers are assigned
 *	by the USB forum.  Products may choose to implement classes,
 *	or be vendor-specific.  Interface classes specify behavior only
 *	of a given interface; other interfaces may support other classes.
 * @bInterfaceSubClass: Subclass of interface; associated with bInterfaceClass.
 * @bInterfaceProtocol: Protocol of interface; associated with bInterfaceClass.
 * @bInterfaceNumber: Number of interface; composite devices may use
 *	fixed interface numbers to differentiate between vendor-specific
 *	interfaces.
 * @driver_info: Holds information used by the driver.  Usually it holds
 *	a pointer to a descriptor understood by the driver, or perhaps
 *	device flags.
 *
 * In most cases, drivers will create a table of device IDs by using
 * USB_DEVICE(), or similar macros designed for that purpose.
 * They will then export it to userspace using MODULE_DEVICE_TABLE(),
 * and provide it to the USB core through their usb_driver structure.
 *
 * See the usb_match_id() function for information about how matches are
 * performed.  Briefly, you will normally use one of several macros to help
 * construct these entries.  Each entry you provide will either identify
 * one or more specific products, or will identify a class of products
 * which have agreed to behave the same.  You should put the more specific
 * matches towards the beginning of your table, so that driver_info can
 * record quirks of specific products.
 */
struct usb_device_id {
	/* which fields to match against? */
	__u16		match_flags;

	/* Used for product specific matches; range is inclusive */
	__u16		idVendor;
	__u16		idProduct;
	__u16		bcdDevice_lo;
	__u16		bcdDevice_hi;

	/* Used for device class matches */
	__u8		bDeviceClass;
	__u8		bDeviceSubClass;
	__u8		bDeviceProtocol;

	/* Used for interface class matches */
	__u8		bInterfaceClass;
	__u8		bInterfaceSubClass;
	__u8		bInterfaceProtocol;

	/* Used for vendor-specific interface matches */
	__u8		bInterfaceNumber;

	/* not matched against */
	kernel_ulong_t	driver_info
		__attribute__((aligned(sizeof(kernel_ulong_t))));
};
```

# Вспомогательные структуры
## struct [list_head](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/types.h#L181)
Используется для организации двусвязного списка
```c
struct list_head {
	struct list_head *next;
	struct list_head *prev;
};
```

## struct [hlist_head](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/types.h#L185)
Используется для организации двусвязного списка (обычно для хэш таблиц)
```c
struct hlist_head {
	struct hlist_node *first;
};

struct hlist_node {
	struct hlist_node *next, **pprev;
};

/*
 * Double linked lists with a single pointer list head.
 * Mostly useful for hash tables where the two pointer list head is too wasteful.
 * You lose the ability to access the tail in O(1).
 */
```

## struct [qstr](https://elixir.bootlin.com/linux/v5.4.44/source/include/linux/dcache.h#L47)
```c
/* The hash is always the low bits of hash_len */
#ifdef __LITTLE_ENDIAN
 #define HASH_LEN_DECLARE u32 hash; u32 len
 #define bytemask_from_count(cnt)	(~(~0ul << (cnt)*8))
#else
 #define HASH_LEN_DECLARE u32 len; u32 hash
 #define bytemask_from_count(cnt)	(~(~0ul >> (cnt)*8))
#endif

/*
 * "quick string" -- eases parameter passing, but more importantly
 * saves "metadata" about the string (ie length and the hash).
 *
 * hash comes first so it snuggles against d_parent in the
 * dentry.
 */
struct qstr {
	union {
		struct {
			HASH_LEN_DECLARE;
		};
		u64 hash_len;
	};
	const unsigned char *name;
};
```


# Доп инфа
## struct [ext2_inode](https://elixir.bootlin.com/linux/v5.4.44/source/fs/ext2/ext2.h#L302)
Дисковый inode файловой системы ext2
```c
/*
 * Structure of an inode on the disk
 */
struct ext2_inode {
	__le16	i_mode;		/* File mode */
	__le16	i_uid;		/* Low 16 bits of Owner Uid */
	__le32	i_size;		/* Size in bytes */
	__le32	i_atime;	/* Access time */
	__le32	i_ctime;	/* Creation time */
	__le32	i_mtime;	/* Modification time */
	__le32	i_dtime;	/* Deletion Time */
	__le16	i_gid;		/* Low 16 bits of Group Id */
	__le16	i_links_count;	/* Links count */
	__le32	i_blocks;	/* Blocks count */
	__le32	i_flags;	/* File flags */
	union {
		struct {
			__le32  l_i_reserved1;
		} linux1;
		struct {
			__le32  h_i_translator;
		} hurd1;
		struct {
			__le32  m_i_reserved1;
		} masix1;
	} osd1;				/* OS dependent 1 */
	__le32	i_block[EXT2_N_BLOCKS];/* Pointers to blocks */ // EXT2_N_BLOCKS = 12+1+1+1 = 15
	__le32	i_generation;	/* File version (for NFS) */
	__le32	i_file_acl;	/* File ACL */
	__le32	i_dir_acl;	/* Directory ACL */
	__le32	i_faddr;	/* Fragment address */
	union {
		struct {
			__u8	l_i_frag;	/* Fragment number */
			__u8	l_i_fsize;	/* Fragment size */
			__u16	i_pad1;
			__le16	l_i_uid_high;	/* these 2 fields    */
			__le16	l_i_gid_high;	/* were reserved2[0] */
			__u32	l_i_reserved2;
		} linux2;
		struct {
			__u8	h_i_frag;	/* Fragment number */
			__u8	h_i_fsize;	/* Fragment size */
			__le16	h_i_mode_high;
			__le16	h_i_uid_high;
			__le16	h_i_gid_high;
			__le32	h_i_author;
		} hurd2;
		struct {
			__u8	m_i_frag;	/* Fragment number */
			__u8	m_i_fsize;	/* Fragment size */
			__u16	m_pad1;
			__u32	m_i_reserved2[2];
		} masix2;
	} osd2;				/* OS dependent 2 */
};
```