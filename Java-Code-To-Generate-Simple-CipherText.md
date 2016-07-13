Java Code To Generate Simple CipherText<br>

import java.util.HashMap;<br>
import java.util.Scanner;<br>

public class CaeserCipherNew {<br>
	public static void main(String[] args) {<br>
		String ALPHABET = "abcdefghijklmnopqrstuvwxyz";<br>
		Scanner sc = new Scanner(System.in);<br>
		System.out.println("Enter String : ");<br>
		String pattern = sc.nextLine();<br>
		String result = "";<br>
		HashMap<Integer, String> hm = new HashMap<Integer, String>();<br>
		hm.put(0, "zero");<br>
		hm.put(1, "one");<br>
		hm.put(2, "two");<br>
		hm.put(3, "three");<br>
		hm.put(4, "four");<br>
		hm.put(5, "five");<br>
		hm.put(6, "six");<br>
		hm.put(7, "seven");<br>
		hm.put(8, "eight");<br>
		hm.put(9, "nine");<br>
		for (int i = 0; i < pattern.length(); i++) {<br>
			try {<br>
				int temp = Integer.parseInt(pattern.charAt(i)+"");<br>
				result = result+hm.get(temp);<br>
			} catch (Exception e) {<br>
				result = result + ALPHABET.indexOf(pattern.charAt(i));<br>
			}<br>
		}<br>
		System.out.println(result);<br>		
		sc.close();<br>
	}<br>
}<br>

