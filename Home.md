Welcome to the DynamicProgramming wiki!

//Java Code to Print String Permutations<br>

<h5>import java.util.HashSet;<br>
import java.util.Scanner;<br>
import java.util.Set;<br>
public class StringPermutations {<br>
	public static void main(String[] args) {<br>
		Scanner sc = new Scanner(System.in);<br>
		System.out.println("Enter the String...");<br>
		String s = sc.nextLine();<br>
		System.out.println("\nString " + s + ":\nPermutations: " + StringPermutations(s));<br>
	}<br>
	public static Set<String> StringPermutations(String str) {<br>
		Set<String> result = new HashSet<String>();<br>
		if (str == null) {<br>
			return null;<br>
		} else if (str.length() == 0) {<br>
			result.add("");<br>
			return result;<br>
		}<br>
		char firstChar = str.charAt(0);<br>
		String rem = str.substring(1);<br>
		Set<String> words = StringPermutations(rem);<br>
		for (String newString : words) {<br>
			for (int i = 0; i <= newString.length(); i++) {<br>
				result.add(charAdd(newString, firstChar, i));<br>
			}<br>
		}<br>
		return result;<br>
	}<br>
	public static String charAdd(String str, char c, int j) {<br>
		String first = str.substring(0, j);<br>
		String last = str.substring(j);<br>
		return first + c + last;<br>
	}<br>
}<br>
