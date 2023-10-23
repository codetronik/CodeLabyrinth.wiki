This page describes a pass that makes static analysis difficult by encrypting branch addresses.

```
// Example source
int main()
{
	int a = 0;
	if (a>1)
	{
		a=2;
	}

	return 0;
}
```
<img src="https://github.com/codetronik/CodeLabyrinth/assets/16525128/b0e52d14-ad29-439c-ba32-15c938c589ab">

It branches to false (%5) or true (%6) according to the result %4.

The figure below is IR after applying Pass.

<img src="https://github.com/codetronik/CodeLabyrinth/assets/16525128/049e9892-0353-4c75-ac9b-259c4cfbd187">


Encryption:
Add a random value to the false block address and the true block address and store it in the table.

Decryption:
Gets the block address from the table using the result %4 as the index.
Subtract the random value from the block address.


Static analysis is difficult in decompilers such as IDA because indirectbr IR is compiled to branch using registers.