1. Mark the string GlobalVariable to be encrypted.
2. Create a BasicBlock that decrypts encrypted strings and a BasicBlock that releases memory allocated by Malloc.
3. After dividing the existing BasicBlock into three, decryption and free BasicBlocks are inserted between them.
4. Create a new GlobalVariable to store encrypted strings.
5. Create a key, encrypt the marked GlobalVariable string, and store it to the new GlobalVariable.
6. Insert code that decrypts the new GlobalVariable into the decryption BasicBlock.
7. Insert the code that releases the memory allocated by malloc into the free BasicBlock.
8. Replace the marked GlobalVariable with the address allocated by malloc.

Example
```
// Original
printf("1")

// Modified
char* mem = malloc(2);
mem[0] = newGlobalVariable[0] ^ 0x16;
mem[1] = newGlobalVariable[1] ^ 0x20;
printf(mem);
free(mem);
```

![image](https://github.com/codetronik/CodeLabyrinth/assets/16525128/4b466807-cf80-454d-8def-b6b3b4252fdd)

![image](https://github.com/codetronik/CodeLabyrinth/assets/16525128/54133059-3e6d-4cb9-86f2-b6262cb66138)
