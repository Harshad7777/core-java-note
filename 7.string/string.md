# String Notes & Programs in Java

[String Key Points](#string-key-points) | [Code Links](#code-links)

## String Key Points

### 1. What is `String` in Java?

- `String` is a **`final` class** in `java.lang` package representing a sequence of characters.
- It implements `Serializable`, `Comparable<String>`, and `CharSequence`.
- A `String` object is **immutable** — once created, its value cannot be changed.
- From **Java 9+**, `String` stores characters internally in a `byte[]` with an encoding flag (Compact Strings) instead of `char[]` to save memory.

---

### 2. Ways to Create a `String` & String Constant Pool (SCP)

1. **Using String Literal** (Recommended):
   ```java
   String s1 = "Java";
   String s2 = "Java"; // Reuses same object from SCP (s1 == s2 is true)
   ```
   - Stored in the **String Constant Pool (SCP)** inside the Heap memory.
   - If the literal already exists in SCP, no new object is created.

2. **Using `new` Keyword**:
   ```java
   String s3 = new String("Java"); // Creates new object in Heap (s1 == s3 is false)
   ```
   - Always creates a **new object in Heap** memory (and adds `"Java"` to SCP if not already present).

3. **`intern()` Method**:
   - `s3.intern()` returns the reference from SCP (adding the string to SCP if not already there), so `s1 == s3.intern()` is `true`.

---

### 3. Why is `String` Immutable?

Any modification (like `concat()`, `toUpperCase()`, `replace()`) creates a **new `String` object** instead of altering the original:

```java
String s = "Hello";
s.concat(" World");
System.out.println(s); // Still "Hello" (result wasn't reassigned)
```

**Reasons for Immutability:**
- **String Pool Safety:** Multiple references can safely share `"Java"` in SCP without one variable corrupting another's value.
- **Security:** Strings hold sensitive config like DB URLs, usernames, file paths, and class names.
- **Thread Safety:** Immutable objects are naturally thread-safe without synchronization.
- **HashCode Caching:** `String` caches its `hashCode()`, making it fast and reliable as a `HashMap` / `HashSet` key.

---

### 4. `==` vs `.equals()` vs `.compareTo()`

| Comparison | Checks | Example (`"Java"` vs `new String("Java")`) |
| --- | --- | --- |
| `s1 == s2` | Memory reference (address) | `false` |
| `s1.equals(s2)` | Exact character content (case-sensitive) | `true` |
| `s1.equalsIgnoreCase(s2)` | Content ignoring case | `true` |
| `s1.compareTo(s2)` | Lexicographical order (`<0`, `0`, `>0`) | `0` |

---

### 5. `String` vs `StringBuilder` vs `StringBuffer`

| Feature | `String` | `StringBuilder` | `StringBuffer` |
| --- | --- | --- | --- |
| Mutability | Immutable | Mutable | Mutable |
| Thread Safety | Thread-safe | Not thread-safe | Thread-safe (synchronized) |
| Performance | Slow on repeated concat | Fastest | Slower than `StringBuilder` |
| Storage | SCP / Heap | Heap | Heap |
| Use Case | Fixed text, Map keys | Single-threaded loops/edits | Multi-threaded edits |

---

### 6. Essential `String` Methods

- **Length & Access:** `length()`, `charAt(int index)`, `toCharArray()`
- **Searching:** `indexOf(...)`, `lastIndexOf(...)`, `contains(...)`, `startsWith(...)`, `endsWith(...)`
- **Extraction:** `substring(int begin)`, `substring(int begin, int end)`
- **Modification (returns new String):** `concat(...)`, `replace(old, new)`, `replaceAll(regex, rep)`, `toUpperCase()`, `toLowerCase()`
- **Whitespace & Empty Checks:** `trim()`, `strip()` (Java 11+), `isEmpty()` (`length() == 0`), `isBlank()` (Java 11+, whitespace-only is `true`)
- **Splitting & Joining:** `split(regex)`, `String.join(delimiter, elements...)`, `String.valueOf(val)`

---

### 7. Quick Interview & Coding Tips

- **Avoid `+` inside loops:** `s = s + ch` creates a new `String` object on every iteration (`O(n²)` time). Use `StringBuilder` instead (`O(n)`).
- **Passwords:** Prefer `char[]` over `String` for passwords because `char[]` can be zeroed out immediately after use, while `String` stays in SCP/Heap until garbage collection.
- **`null` vs Empty vs Blank:** `null` (no object) throws `NullPointerException` on method calls; `""` is empty (`isEmpty() == true`); `"   "` is not empty (`isEmpty() == false`) but is blank (`isBlank() == true`).

---

## Code Links

1. [Q1. Count Vowels, Consonants, Digits, and Special Characters in String](#q1-count-vowels-consonants-digits-and-special-characters-in-string)
2. [Q2. Reverse Each Word Individually in Sentence](#q2-reverse-each-word-individually-in-sentence)
3. [Q3. Find Most Frequently Occurring Character in String](#q3-find-most-frequently-occurring-character-in-string)
4. [Q4. Check Whether Two Strings are Anagrams](#q4-check-whether-two-strings-are-anagrams)
5. [Q5. Remove Duplicate Characters from String](#q5-remove-duplicate-characters-from-string)
6. [Q6. Find First Non-Repeating Character in String](#q6-find-first-non-repeating-character-in-string)
7. [Q7. Check Whether String is Palindrome (Ignoring Spaces and Case)](#q7-check-whether-string-is-palindrome-ignoring-spaces-and-case)
8. [Q8. Find Longest Word in Given Sentence](#q8-find-longest-word-in-given-sentence)
9. [Q9. Replace Each Character with Next Character in ASCII Sequence](#q9-replace-each-character-with-next-character-in-ascii-sequence)
10. [Q10. Count Words Ending with Vowel](#q10-count-words-ending-with-vowel)
11. [Q11. Print All Permutations of String](#q11-print-all-permutations-of-string)
12. [Q12. Compress String using Consecutive Character Frequencies](#q12-compress-string-using-consecutive-character-frequencies)
13. [Q13. Check Whether Two Strings are Isomorphic](#q13-check-whether-two-strings-are-isomorphic)
14. [Q14. Find Lexicographically Smallest and Largest Substring of Length K](#q14-find-lexicographically-smallest-and-largest-substring-of-length-k)
15. [Q15. Reverse Only Alphabets in String (Keeping Special Characters Intact)](#q15-reverse-only-alphabets-in-string-keeping-special-characters-intact)


## Q1. Count Vowels, Consonants, Digits, and Special Characters in String

**Problem Statement:**  
Write a Java program to count the number of vowels, consonants, digits, and special characters present in a given string.

*Example Input:* `"Hello World! 123"`
*Example Output:* `Vowels: 3  Consonant: 7  Digits: 3  Special Character: 3`

```java
import java.util.*;
public class Q1
{
	public static void main(String x[])
	{
		Scanner sc = new Scanner(System.in);
		System.out.print("enter the String: ");
		String s1 = sc.nextLine();
		
		int v=0;
		int c=0;
		int d=0;
		int s=0;
		
		for(int i=0; i<s1.length(); i++)
		{
			char ch = s1.charAt(i);
			if(ch=='a' || ch=='e' || ch=='i' || ch=='o' || ch=='u' ||
			ch=='A' || ch=='E' || ch=='I' || ch=='O' || ch=='U') 
				v++;
				
			else if((ch >=65 && ch <= 90) || (ch >= 97 && ch <= 122))
				c++;
			
			else if(ch >= 48 && ch <= 57)
				d++;
			
			else
				s++;
		}
		
		System.out.print("Vowels: "+v+"\t"+"Consonant: "+c+"\t"+"Digits: "+d+"\t"+"Special Character: "+s);
		
	}
}
```

## Q2. Reverse Each Word Individually in Sentence

**Problem Statement:**  
Given a sentence, reverse each word individually without changing the word order.

*Example Input:* `"Java is fun"`
*Example Output:* `"avaJ si nuf"`

```java
import java.util.*;
public class Q2
{
	public static void main(String x[])
	{
		Scanner sc = new Scanner(System.in);
		System.out.print("enter the String: ");
		String s = sc.nextLine();
		String result = "";
		String words[] = s.trim().split("\\s+");
		for(int i=0; i<words.length; i++)
		{
			String word = words[i];
            String rev = "";

            for (int j=word.length()-1; j>=0; j--) 
			{
                rev = rev + word.charAt(j);
            }
			
            result = result + rev + " ";
		}
		
		System.out.print("New String: " + result.trim());
	}
}
```

## Q3. Find Most Frequently Occurring Character in String

**Problem Statement:**  
Write a Java program to find the most frequently occurring character in a given string.

*Example Input:* `"success"`
*Example Output:* `Most Frequent Character: s`

```java
import java.util.*;
public class Q3
{
	public static void main(String x[])
	{
		Scanner sc = new Scanner(System.in);
		System.out.print("enter string: ");
		String s = sc.nextLine();
		
		char ch[] = s.toCharArray();
		
		char c = ch[0];
		int maxCount=0;
		boolean visited[] = new boolean[ch.length];
		
		for(int i=0; i<ch.length; i++)
		{
			if(visited[i])
				continue;
			
			int count=0;
			for(int j=0; j<ch.length; j++)
			{
				if(ch[i]==ch[j])
				{
					visited[j] = true;
					count++;
				}	
			}
			
			if(count>maxCount)
			{
				maxCount=count;
				c=ch[i];
			}
		}
		
		System.out.print("Max: "+c);
		
	}
}
```

## Q4. Check Whether Two Strings are Anagrams

**Problem Statement:**  
Check whether two given strings are anagrams of each other.

*Example Input:* `String 1: "listen" | String 2: "silent"`
*Example Output:* `Anagrams`

```java
import java.util.*;
public class Q4
{
	public static void main(String x[])
	{
		Scanner sc = new Scanner(System.in);
		System.out.print("Enter String 1: ");
		String s1 = sc.nextLine().replaceAll("\\s+", "").toLowerCase();
		System.out.print("Enter String 2: ");
		String s2 = sc.nextLine().replaceAll("\\s+", "").toLowerCase();
		
		if(s1.length() != s2.length())
		{
			System.out.print("Not Anagrams");
			return;
		}
		
		char[] a1 = s1.toCharArray();
		char[] a2 = s2.toCharArray();
		Arrays.sort(a1);
		Arrays.sort(a2);
		
		if(Arrays.equals(a1, a2))
			System.out.print("Anagrams");
		else
			System.out.print("Not Anagrams");
	}
}
```

## Q5. Remove Duplicate Characters from String

**Problem Statement:**  
Write a Java program to remove duplicate characters from a string and print the unique string.

*Example Input:* `"programming"`
*Example Output:* `"progamin"`

```java
import java.util.*;
public class Q5
{
    public static void main(String[] args) 
	{
		Scanner sc = new Scanner(System.in);
		System.out.print("Enter String: ");
		String s1 = sc.nextLine();
		  
		LinkedHashSet<Character> set = new LinkedHashSet<>();
		   
		for(int i=0; i<s1.length(); i++)
		{
			set.add(s1.charAt(i));
		}
		   
		StringBuilder s2 = new StringBuilder();
		for(char c : set)
		{
			s2.append(c);
		}
		
		System.out.print(s2.toString());
    }
}
```

## Q6. Find First Non-Repeating Character in String

**Problem Statement:**  
Find the first character in a string that does not repeat.

*Example Input:* `"aabbcde"`
*Example Output:* `First non-repeating character: c`

```java
import java.util.*;
public class Q6
{
	public static void main(String x[])
	{
		Scanner sc = new Scanner(System.in);
		System.out.print("enter string: ");
		String s = sc.nextLine();
		for(int i=0; i<s.length(); i++)
		{
			int count=0;
			char c = s.charAt(i);
			for(int j=0; j<s.length(); j++)
			{
				char ch = s.charAt(j);
				if(c==ch)
					count++;
			}
			
			if(count==1)
			{
				System.out.print(c);
				break;
			}
		}
	}
}
```

## Q7. Check Whether String is Palindrome (Ignoring Spaces and Case)

**Problem Statement:**  
Check whether a given string is a palindrome, ignoring spaces and case sensitivity.

*Example Input:* `"A man a plan a canal Panama"`
*Example Output:* `Palindrome`

```java
import java.util.*;
public class Q7
{
	public static void main(String x[])
	{
		Scanner sc = new Scanner(System.in);
		System.out.print("enter string: ");
		String s = sc.nextLine().toLowerCase();
		
		int left=0, right=s.length()-1;
		boolean flag=true;
		while(left < right)
		{
			if (s.charAt(left) == ' ') 
			{
                left++;
                continue;
            }

            if (s.charAt(right) == ' ') 
			{
                right--;
                continue;
            }
			
			if(s.charAt(left) != s.charAt(right))
			{
				flag=false;
				break;
			}
			left++;
			right--;
		}
		
		if(flag)
			System.out.print("Palindrome");
		else
			System.out.print("Not Palindrome");
	}
}
```

## Q8. Find Longest Word in Given Sentence

**Problem Statement:**  
Write a Java program to find the longest word in a given sentence.

*Example Input:* `"Java Collection Framework is powerful"`
*Example Output:* `Longest Word: Framework`

```java
import java.util.*;
public class Q8
{
	public static void main(String x[])
	{
		Scanner sc = new Scanner(System.in);
		System.out.print("enter string: ");
		String s = sc.nextLine();
		String ch[] = s.split(" ");
		String longest = "";
		int max=0;
		for(int i=0; i<ch.length; i++)
		{
		
			int len = ch[i].length();
			if(len > max)
			{
				max = len;
				longest = ch[i];
			}		
		}
		
		System.out.print("Longest Word: "+longest);
	}
}
```

## Q9. Replace Each Character with Next Character in ASCII Sequence

**Problem Statement:**  
Replace each character in the string with the next character in the ASCII sequence.

*Example Input:* `"abcd"`
*Example Output:* `"bcde"`

```java
import java.util.*;
public class Q9
{
	public static void main(String x[])
	{
		Scanner sc = new Scanner(System.in);
		System.out.print("enter string: ");
		String s = sc.nextLine();
		String s1 = "";
		for(int i=0; i<s.length(); i++)
		{
			char ch = s.charAt(i);
			ch = (char)(ch+1);
			s1 +=ch;
		}
		
		System.out.print("New String: "+s1);
	}
}
```

## Q10. Count Words Ending with Vowel

**Problem Statement:**  
Count how many words in a string end with a vowel.

*Example Input:* `"Java is easy to learn"`
*Example Output:* `Count: 3`

```java
import java.util.*;
public class Q10
{
	public static void main(String x[])
	{
		Scanner sc = new Scanner(System.in);
		System.out.print("enter string: ");
		String s = sc.nextLine();
		String words[] = s.trim().split("\\s+");
		int count=0;
		for(int i=0; i<words.length; i++)
		{
			String w = words[i];
			if(w.isEmpty()) continue;
			char last = Character.toLowerCase(w.charAt(w.length()-1));
			if(last == 'a' || last == 'e' || last == 'i' || last == 'o' || last == 'u')
				count++;
		}
		
		System.out.print("Count: "+count);
	}
}
```

## Q11. Print All Permutations of String

**Problem Statement:**  
Write a Java program to print all permutations of a given string.

*Example Input:* `"abc"`
*Example Output:* `abc acb bac bca cab cba`

**Explanation:**  
Fix one character at a time and rearrange remaining characters to generate all n! arrangements.

```java
import java.util.*;
public class Q11 
{
    static void permute(String str, String ans)
    {
        if (str.length() == 0)
        {
            System.out.print(ans + " ");
            return;
        }

        for (int i = 0; i < str.length(); i++)
        {
            char ch = str.charAt(i);
            String remaining = str.substring(0, i) + str.substring(i + 1);
            permute(remaining, ans + ch);
        }
    }

    public static void main(String[] args) 
	{
		Scanner sc = new Scanner(System.in);
		System.out.print("enter string: ");
        String s = sc.nextLine();
        permute(s, "");
    }
}
```

## Q12. Compress String using Consecutive Character Frequencies

**Problem Statement:**  
Compress a string such that consecutive repeated characters are replaced by the character followed by its count.

*Example Input:* `"aabcccccaaa"`
*Example Output:* `"a2b1c5a3"`

```java
import java.util.*;
public class Q12
{
	public static void main(String x[])
	{
		Scanner sc = new Scanner(System.in);
		System.out.print("enter string: ");
		String s = sc.nextLine();
			
		String result = "";
		int i = 0;
		while(i < s.length())
		{
			char c = s.charAt(i);
			int count = 1;
			while(i + 1 < s.length() && s.charAt(i + 1) == c)
			{
				count++;
				i++;
			}
			
			result = result + c + count;
			i++;
		}
		
		System.out.print("New String: "+result);
	}
}
```

## Q13. Check Whether Two Strings are Isomorphic

**Problem Statement:**  
Check whether two strings are isomorphic (characters in the first string can be mapped uniquely to characters in the second string).

*Example Input:* `String 1: "egg" | String 2: "add"`
*Example Output:* `Isomorphic`

```java
import java.util.*;
public class Q13
{
	public static void main(String x[])
	{
		Scanner sc = new Scanner(System.in);
		System.out.print("enter string 1: ");
		String s1 = sc.nextLine();
		System.out.print("enter string 2: ");
		String s2 = sc.nextLine();
		
		if(s1.length() != s2.length())
		{
			System.out.print("Not Isomorphic");
			return;
		}
		
		Map<Character, Character> map1 = new HashMap<>();
		Map<Character, Character> map2 = new HashMap<>();
		boolean isIsomorphic = true;
		
		for(int i=0; i<s1.length(); i++)
		{
			char c1 = s1.charAt(i);
			char c2 = s2.charAt(i);
			
			if(map1.containsKey(c1) && map1.get(c1) != c2)
			{
				isIsomorphic = false;
				break;
			}
			if(map2.containsKey(c2) && map2.get(c2) != c1)
			{
				isIsomorphic = false;
				break;
			}
			map1.put(c1, c2);
			map2.put(c2, c1);
		}
		
		if(isIsomorphic)
			System.out.print("Isomorphic");
		else
			System.out.print("Not Isomorphic");
	}
}
```

## Q14. Find Lexicographically Smallest and Largest Substring of Length K

**Problem Statement:**  
Given a string and an integer K, find the lexicographically smallest and largest substring of length K.

*Example Input:* `String: "welcometojava" | K = 3`
*Example Output:* `Smallest: ava | Largest: wel`

```java
import java.util.*;
public class Q14
{
	public static void main(String x[])
	{
		Scanner sc = new Scanner(System.in);
		System.out.print("enter string: ");
		String s = sc.next();
		System.out.print("enter K: ");
		int k = sc.nextInt();
		
		if(k <= 0 || k > s.length())
		{
			System.out.println("Invalid K");
			return;
		}
		
		String max = s.substring(0, k);
		String min = s.substring(0, k);
		
		for(int i=1; i<=s.length()-k; i++)
		{
			String currentString = s.substring(i, i + k);
		
			if(max.compareTo(currentString) < 0)
				max = currentString;

			if(min.compareTo(currentString) > 0)
				min = currentString;
		}
		
		System.out.println("Smallest: " + min);
		System.out.println("Largest: " + max);
	}
}
```

## Q15. Reverse Only Alphabets in String (Keeping Special Characters Intact)

**Problem Statement:**  
Reverse only alphabets in a string while keeping special characters in their original positions.

*Example Input:* `"a-bC-dQq!"`
*Example Output:* `"q-Qd-Cba!"`

```java
import java.util.*;
public class Q15
{
	public static void main(String x[])
	{
		Scanner sc = new Scanner(System.in);
		System.out.print("enter string: ");
		String s = sc.nextLine();
		
		char ch[] = s.toCharArray();
		int start = 0, end = ch.length-1;
		while(start < end)
		{
			if(!Character.isLetter(ch[start]))
			{
				start++;
			}
			else if(!Character.isLetter(ch[end]))
			{
				end--;
			}
			else
			{
				char c = ch[start];
				ch[start]=ch[end];
				ch[end] = c;
				start++;
				end--;
			}
		}
		
		String s1 = new String(ch);
		System.out.print("New String: "+s1);
	}
}
```
