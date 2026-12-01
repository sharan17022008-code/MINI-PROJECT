# MINI-PROJECT
Banking Management System
class InsufficientBalance(Exception):
    pass
class BankAccount:
    def __init__(self, acc_no, name, balance):
        self.__acc_no = acc_no
        self.__name = name
        self.__balance = balance

    def deposit(self, amount):
        if amount < 0:
            raise ValueError("Enter a valid amount")

        self.__balance += amount
        self.save_transaction("Deposited", amount)

    def withdraw(self, amount):
        if amount > self.__balance:
            raise InsufficientBalance("Insufficient Balance")

        if amount < 0:
            raise ValueError("Enter a valid amount")

        self.__balance -= amount
        self.save_transaction("Withdraw", amount)

    def check_balance(self):
        print("Current Balance:", self.__balance)

    def display_details(self):
        print("\nAccount Details")
        print("---------------")
        print("Account Number:", self.__acc_no)
        print("Account Holder:", self.__name)
        print("Current Balance:", self.__balance)

    def save_transaction(self, transaction, amount):
        with open("transactions.txt", "a") as file:
            file.write(transaction + ": " + str(amount) + "\n")
try:
    acc_no = input("Enter Account Number: ")
    name = input("Enter Account Holder: ")
    balance = float(input("Enter Initial Balance: "))

    account = BankAccount(acc_no, name, balance)
    withdraw=float(input("\nEnter withdraw Amount: "))
    account.withdraw(withdraw)

    deposit = float(input("\nEnter Deposit Amount: "))
    account.deposit(deposit)

    account.display_details()

    print("\nTransaction saved successfully.")

except InsufficientBalance as e:
    print("Error:", e)

except ValueError as e:
    print("Error:", e)

except Exception:
    print("Something went wrong")
