# CAESAR-CIPHER

## PROGRAM
``` java
import java.util.*;

class Main
{
	public static void main (String[] args) throws java.lang.Exception
	{
		Scanner sc=new Scanner(System.in);
		String s = sc.nextLine();
		String c="";
		int k=sc.nextInt();
		k= (k+26)%26;
		for(int i=0;i<s.length();i++){
		    c+=(char)(s.charAt(i) + k);
		}
		System.out.println("Caesar cipher text:"+c);

	}
}
```


## OUTPUT
<img width="557" height="237" alt="image" src="https://github.com/user-attachments/assets/5f3de23f-91c7-488f-975f-d7c894e98afa" />
