**Store each Expense**

**Code** :

expenses = \[]

total = 0

for i in range(3):

&#x20;   expense = input("Expense: ")

&#x20;   amount = float(input("Amount: "))

&#x20;  expenses.append((expense, amount))

&#x20;   total = total + amount

print("Total spent:", total)



**feature added** : expenses = \[] creates an empty list.

append() stores each expense and its amount.

Now the program remembers every expense, not just the total.



**OUTPUT** 

Expense: goods

Amount: 1696089    

Expense: wire   

Amount: 60000

Expense: food 

Amount: 8000

Total spent: 1764089.0



**Display all expense**

&#x20;

print("\\nExpenses:")

for expense, amount in expenses:

&#x20;   print(expense, "-", amount)



**OUTPUT :**

&#x20;Expense: goods

Amount: 50000

Expense: gas

Amount: 780

Total spent: 59680.0

Expenses:

food - 8900.0

goods - 50000.0

gas - 780.0



