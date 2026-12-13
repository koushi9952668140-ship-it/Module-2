## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
~~~
num=int(input("enter a number:"))
temp=num
rev=0
while temp>0:
    rev=(10*rev)+temp%10
    temp=temp//10
if rev==num:
    print("the number is palindrome")
else:
    print("the number is not palindrome")
~~~
## Output
<img width="866" height="292" alt="Screenshot 2026-12-13 102509" src="https://github.com/user-attachments/assets/2295d8f5-b091-4c08-8533-be85054a048c" />

## Result
the program was executed successfully.
