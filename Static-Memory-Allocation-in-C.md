# C에서 메모리 동적/정적 할당

`main.cpp`

```
#include <time.h>

extern void alloc_by_pool(int N);
extern void dynamic_alloc_wo_free(int N);
extern void dynamic_alloc_and_free(int N);

#define MAX_NODE 1000000

int main(){
	setbuf(stdout, NULL);
	int st = clock();

	for (int t = 0; t < 10; t++){
		alloc_by_pool(MAX_NODE);
	}
	int pooling = (clock() - st) / (CLOCKS_PER_SEC / 1000);
	
	st = clock();
	for (int t = 0; t < 10; t++){
		dynamic_alloc_and_free(MAX_NODE);
	}
	int dynamic = (clock() - st) / (CLOCKS_PER_SEC / 1000);

	st = clock();
	for (int t = 0; t < 10; t++){
		dynamic_alloc_wo_free(MAX_NODE); // without free
	}
	int dynamic_wo_delete = (clock() - st) / (CLOCKS_PER_SEC / 1000);

	printf("Pooling: %d\n", pooling);
	printf("Dynamic: %d\n", dynamic);
	printf("WO free: %d\n", dynamic_wo_delete);
	return 0;
}
```

`User.cpp`

```c
#define MAX_NODE 1000000

struct Node{
	int a;
	int b;
	char c[5];
	Node* next;
	Node* prev;
};

static Node node_pool[MAX_NODE];
static int last_alloc = 0;
#define new_Node() (&node_pool[last_alloc++])

static Node* pnode[MAX_NODE];

void alloc_by_pool(int N){
	last_alloc = 0;
	for (register int i = 0; i < N; i++)
		pnode[i] = new_Node();
}

void dynamic_alloc_and_free(int N){
	for (register int i = 0; i < N; i++)
		pnode[i] = new Node();

	for (register int i = 0; i < N; i++)
		delete pnode[i];
}

void dynamic_alloc_wo_free(int N){
	for (register int i = 0; i < N; i++)
		pnode[i] = new Node();
}
```