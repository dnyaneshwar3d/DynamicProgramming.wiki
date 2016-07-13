Java Code To Caesar Cipher Encryption And Decryption<br>

import java.util.Scanner;<br>
public class CaesarCipher<br>
{<br>
    public static final String ALPHABET = "abcdefghijklmnopqrstuvwxyz";<br>
    public static String encrypt(String plainText, int shiftKey)<br>
    {<br>
        plainText = plainText.toLowerCase();<br>
        String cipherText = "";<br>
        for (int i = 0; i < plainText.length(); i++)<br>
        {<br>
            int charPosition = ALPHABET.indexOf(plainText.charAt(i));<br>
            int keyVal = (shiftKey + charPosition) % 26;<br>
            char replaceVal = ALPHABET.charAt(keyVal);<br>
            cipherText += replaceVal;<br>
        }<br>
        return cipherText;<br>
    }<br>
    public static String decrypt(String cipherText, int shiftKey)<br>
    {<br>
        cipherText = cipherText.toLowerCase();<br>
        String plainText = "";<br>
        for (int i = 0; i < cipherText.length(); i++)<br>
        {
            int charPosition = ALPHABET.indexOf(cipherText.charAt(i));<br>
            int keyVal = (charPosition - shiftKey) % 26;<br>
            if (keyVal < 0)<br>
            {<br>
                keyVal = ALPHABET.length() + keyVal;<br>
            }<br>
            char replaceVal = ALPHABET.charAt(keyVal);<br>
            plainText += replaceVal;<br>
        }<br>
        return plainText;<br>
    }<br>
    public static void main(String[] args)<br>
    {<br>
        Scanner sc = new Scanner(System.in);<br>
        System.out.println("Enter the String for Encryption: ");<br>
        String message = new String();<br>
        message = sc.next();<br>
        System.out.println(encrypt(message, 3));<br>
        System.out.println(decrypt(encrypt(message, 3), 3));<br>
        sc.close();<br>
    }<br>
}<br>